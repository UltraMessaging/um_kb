# Native Callback Receivers

Java native callback receivers for bypassing JVM safepoints on the message-delivery path.

<!-- mdtoc-start -->
&bull; [Native Callback Receivers](#native-callback-receivers)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Overview](#overview)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [When to Use](#when-to-use)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Prerequisites](#prerequisites)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Example 1: Standard Native Callback Receiver](#example-1-standard-native-callback-receiver)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [How it works](#how-it-works)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Java: `NativeCB.java`](#java-nativecbjava)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [C: `nativecb.c`](#c-nativecbc)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Example 2: XSP + Native Callback Receiver](#example-2-xsp--native-callback-receiver)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [How XSP changes the picture](#how-xsp-changes-the-picture)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Java: `NativeCBXSP.java`](#java-nativecbxspjava)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [C: `nativecbxsp.c`](#c-nativecbxspc)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Building](#building)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Running](#running)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Key Points](#key-points)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Related](#related)  
<!-- TOC created by './mdtoc.pl kb/native-callback-receivers.md' (see https://github.com/fordsfords/mdtoc) -->
<!-- mdtoc-end -->

## Overview

Starting with UM 6.17.3, Java applications can register a C function
pointer as the receive callback for an `LBMReceiver`, bypassing the
JNI upcall into Java on the message-delivery path.  Because the C
callback runs on a pthread that the JVM does not manage, JVM safepoints
(garbage collection, JIT deoptimization, biased-lock revocation) cannot
stall message delivery.

This article provides two runnable examples:

1. **Standard receiver** — a plain `LBMReceiver` with a native callback.
2. **XSP receiver** — the same native callback, but with transport
   sessions mapped to XSP threads via a round-robin
   `LBMTransportMappingCallback`.

For the full feature description, see the
[Native Callback Receivers (Java)](https://ultramessaging.github.io/currdoc/doc/Design/applicationdesignprinciples.html#nativecallbackreceivers)
section in the Concepts Guide.

> **Note:** Wildcard receiver and Hot-Failover receiver examples are not
> yet included.  The API supports all three receiver types; see the
> Concepts Guide for the constructor signatures.

## When to Use

Adopt native callbacks only after profiling shows that JVM safepoint
stalls on the UM context thread cause packet loss or latency jitter.
For most applications, the standard Java `onReceive` callback is
sufficient and simpler to maintain.

The canonical symptom: a high-rate Java receiver drops packets during
GC or JIT deoptimization events, visible as gaps in sequence numbers
or `onload_stackdump` showing queue overflow during safepoint windows.

## Prerequisites

- **UM 6.17.3 or later** (the `NativeLBMReceiverCallback` class is not
  present in earlier releases).
- **JDK 11 or later** with JNI headers (`$JAVA_HOME/include/`).
- **GCC** (Linux) or a C compiler that can produce a shared library.
- **UM installation** with the C headers (`$LBM/include/lbm/lbm.h`)
  and the UM Java JAR (`UMS_6.17.3.jar` or equivalent).

## Example 1: Standard Native Callback Receiver

### How it works

The Java side loads a native library (`libnativecb.so`), obtains the
address of a C callback function, wraps it in a
`NativeLBMReceiverCallback`, and passes it to the `LBMReceiver`
constructor.  UM's context thread then calls the C function directly
for every message — no JNI upcall into Java occurs on the hot path.

### Java: `NativeCB.java`

```java
import com.latencybusters.lbm.LBM;
import com.latencybusters.lbm.LBMContext;
import com.latencybusters.lbm.LBMContextAttributes;
import com.latencybusters.lbm.LBMReceiver;
import com.latencybusters.lbm.LBMTopic;
import com.latencybusters.lbm.NativeLBMReceiverCallback;

public class NativeCB {

    // Load the shared library containing the C callback.
    static { System.loadLibrary("nativecb"); }

    public static void main(String[] args) throws Exception {
        if (args.length < 1) {
            System.err.println("usage: NativeCB <topic> [runSeconds]");
            System.exit(2);
        }
        String topic = args[0];
        long runSeconds = args.length > 1 ? Long.parseLong(args[1]) : 30;

        new LBM().setLogger(
            (level, message) -> System.err.println("[LBM] " + message));
        LBMContext ctx = new LBMContext(new LBMContextAttributes());

        // Get the C function pointer from the native library.
        long fnPtr = nativeCallbackFn();

        // Create the receiver with a native callback.
        // The second argument (clientData) is passed as the third
        // argument to the C callback.  Here we pass 0 (NULL) for
        // simplicity; a real application would pass a pointer to
        // a C struct holding per-receiver state.
        NativeLBMReceiverCallback nativeCb =
                new NativeLBMReceiverCallback(fnPtr, 0);
        LBMTopic tp = ctx.lookupTopic(topic);
        LBMReceiver rcv = new LBMReceiver(ctx, tp, nativeCb);

        System.out.printf("Receiver created on topic '%s'%n", topic);
        System.out.println(
            "Callback runs on UM context thread; NO JVM upcall.");

        try {
            Thread.sleep(runSeconds * 1000);
        } finally {
            rcv.close();
            ctx.close();
        }
    }

    // Returns the address of the C receive callback function.
    private static native long nativeCallbackFn();
}
```

### C: `nativecb.c`

```c
#include <jni.h>
#include <stdio.h>
#include <lbm/lbm.h>

/* The receive callback — called by UM's context thread, NOT by the JVM. */
int rcv_handle_msg(lbm_rcv_t *rcv, lbm_msg_t *msg, void *clientd)
{
    switch (msg->type) {
    case LBM_MSG_DATA:
        printf("[%s][%s][%u], %lu bytes\n",
               msg->topic_name, msg->source,
               msg->sequence_number, (unsigned long)msg->len);
        break;
    case LBM_MSG_BOS:
        printf("[%s][%s], Beginning of Transport Session\n",
               msg->topic_name, msg->source);
        break;
    case LBM_MSG_EOS:
        printf("[%s][%s], End of Transport Session\n",
               msg->topic_name, msg->source);
        break;
    case LBM_MSG_UNRECOVERABLE_LOSS:
        printf("[%s][%s][%u], LOST\n",
               msg->topic_name, msg->source, msg->sequence_number);
        break;
    default:
        printf("[%s][%s], event type %d\n",
               msg->topic_name, msg->source, msg->type);
        break;
    }
    return 0;
}

/*
 * JNI entry point: returns the address of rcv_handle_msg so the
 * Java side can pass it to NativeLBMReceiverCallback.
 */
JNIEXPORT jlong JNICALL
Java_NativeCB_nativeCallbackFn(JNIEnv *env, jclass cls)
{
    (void)env; (void)cls;
    return (jlong)(intptr_t)&rcv_handle_msg;
}
```

## Example 2: XSP + Native Callback Receiver

### How XSP changes the picture

This example adds XSP (Transport Services Provider) to the native
callback pattern.  A `LBMTransportMappingCallback` distributes incoming
transport sessions across a pool of XSP threads in round-robin order.
The native C callback fires on the XSP thread assigned to each
transport session, not on the context thread.

The C callback itself is identical to Example 1 — the XSP thread
reassignment is transparent to it.

> **Thread safety:** If multiple XSPs are in use, the same callback
> may fire concurrently from different XSP threads.  The callback and
> any data structures it writes to must be thread-safe.

### Java: `NativeCBXSP.java`

```java
import com.latencybusters.lbm.*;

public class NativeCBXSP {

    static { System.loadLibrary("nativecbxsp"); }

    private LBMRoundRobinXSPMappingHandler rrHelper = null;
    private LBMContext ctx = null;
    private static final int NUM_XSPS = 3;
    private LBMObjectRecycler objRec = new LBMObjectRecycler();

    public static void main(String[] args) throws Exception {
        new NativeCBXSP(args);
    }

    private NativeCBXSP(String[] args) throws Exception {
        if (args.length < 1) {
            System.err.println("usage: NativeCBXSP <topic> [runSeconds]");
            System.exit(2);
        }
        String topic = args[0];
        long runSeconds = args.length > 1 ? Long.parseLong(args[1]) : 30;

        new LBM().setLogger(
            (level, message) -> System.err.println("[LBM] " + message));

        // Create context with round-robin XSP transport mapping.
        LBMContextAttributes ctx_attr = new LBMContextAttributes();
        ctx_attr.setObjectRecycler(objRec, null);

        rrHelper = new LBMRoundRobinXSPMappingHandler();
        ctx_attr.setTransportMappingCallback(rrHelper, null);

        ctx = new LBMContext(ctx_attr);
        rrHelper.preallocateXSPs();

        // Create the receiver with a native callback (same as Example 1).
        long fnPtr = nativeCallbackFn();
        NativeLBMReceiverCallback nativeCb =
                new NativeLBMReceiverCallback(fnPtr, 0);
        LBMTopic tp = ctx.lookupTopic(topic);
        LBMReceiver rcv = new LBMReceiver(ctx, tp, nativeCb);

        System.out.printf("XSP receiver created on topic '%s'%n", topic);
        System.out.println(
            "Callback runs on XSP thread; NO JVM upcall.");

        try {
            Thread.sleep(runSeconds * 1000);
        } finally {
            rcv.close();
            ctx.close();
        }
    }

    // --- XSP round-robin mapping ---

    class LBMRoundRobinXSPMappingHandler
            implements LBMTransportMappingCallback {
        int counter = 0;
        LBMRoundRobinXSPEntry[] entries =
                new LBMRoundRobinXSPEntry[NUM_XSPS];

        LBMRoundRobinXSPMappingHandler() {
            for (int i = 0; i < NUM_XSPS; i++)
                entries[i] = new LBMRoundRobinXSPEntry(i);
        }

        void preallocateXSPs() throws LBMException {
            for (int i = 0; i < NUM_XSPS; i++) {
                LBMXSPAttributes xattr = new LBMXSPAttributes();
                LBMContextAttributes cattr = new LBMContextAttributes();
                entries[i].xsp = new LBMXSP(ctx, cattr, xattr);
            }
        }

        public LBMXSP onTransportMapping(
                LBMContext context,
                LBMNewTransportInfo info,
                Object cbArg) {
            System.out.println("NEW TRANSPORT: " + info.getSourceString()
                + " -> XSP[" + counter + "]");
            LBMXSP xsp = entries[counter].xsp;
            counter = (counter + 1) % NUM_XSPS;
            return xsp;
        }
    }

    static class LBMRoundRobinXSPEntry {
        int index;
        LBMXSP xsp;
        LBMRoundRobinXSPEntry(int i) { index = i; xsp = null; }
    }

    private static native long nativeCallbackFn();
}
```

### C: `nativecbxsp.c`

The C callback is identical to `nativecb.c` — the only difference is
the JNI function name (`Java_NativeCBXSP_nativeCallbackFn` instead of
`Java_NativeCB_nativeCallbackFn`):

```c
#include <jni.h>
#include <stdio.h>
#include <lbm/lbm.h>

int rcv_handle_msg(lbm_rcv_t *rcv, lbm_msg_t *msg, void *clientd)
{
    /* Identical to nativecb.c — see Example 1. */
    switch (msg->type) {
    case LBM_MSG_DATA:
        printf("[%s][%s][%u], %lu bytes\n",
               msg->topic_name, msg->source,
               msg->sequence_number, (unsigned long)msg->len);
        break;
    case LBM_MSG_BOS:
        printf("[%s][%s], Beginning of Transport Session\n",
               msg->topic_name, msg->source);
        break;
    case LBM_MSG_EOS:
        printf("[%s][%s], End of Transport Session\n",
               msg->topic_name, msg->source);
        break;
    default:
        break;
    }
    return 0;
}

JNIEXPORT jlong JNICALL
Java_NativeCBXSP_nativeCallbackFn(JNIEnv *env, jclass cls)
{
    (void)env; (void)cls;
    return (jlong)(intptr_t)&rcv_handle_msg;
}
```

## Building

Set environment variables for your UM installation (adjust paths as
needed):

```bash
# Point to your UM installation.
export LBM=/path/to/UMQ_6.17.3/Linux-glibc-2.17-x86_64
export LBMJ=/path/to/UMQ_6.17.3/java
export JAVA_HOME=/path/to/jdk-11   # JDK 11 or later

# Set library and classpath.
export LD_LIBRARY_PATH="$LBM/lib:.:$LD_LIBRARY_PATH"
export CLASSPATH="$LBMJ/UMS_6.17.3.jar:."
```

Build the native libraries and Java classes:

```bash
# Example 1: standard receiver
gcc -shared -fPIC -pthread -Wall -std=gnu99 \
    -I$JAVA_HOME/include -I$JAVA_HOME/include/linux \
    -I$LBM/include -I$LBM/include/lbm \
    -L$LBM/lib nativecb.c -llbm -lm -o libnativecb.so

javac -classpath $CLASSPATH NativeCB.java

# Example 2: XSP receiver
gcc -shared -fPIC -pthread -Wall -std=gnu99 \
    -I$JAVA_HOME/include -I$JAVA_HOME/include/linux \
    -I$LBM/include -I$LBM/include/lbm \
    -L$LBM/lib nativecbxsp.c -llbm -lm -o libnativecbxsp.so

javac -classpath $CLASSPATH NativeCBXSP.java
```

## Running

Start a publisher on the topic (e.g., `lbmsrc`), then run the
receiver:

```bash
# Set UM license.
export LBM_LICENSE_INFO="Product=LBM,UME,UMQ,UMDRO:Organization=..."

# Example 1: standard native callback receiver (30 seconds).
java -Djava.library.path=.:$LBM/lib \
     -classpath $CLASSPATH NativeCB mytopic 30

# Example 2: XSP native callback receiver (30 seconds).
java -Djava.library.path=.:$LBM/lib \
     -classpath $CLASSPATH NativeCBXSP mytopic 30
```

Expected output (Example 1):
```
Receiver created on topic 'mytopic'
Callback runs on UM context thread; NO JVM upcall.
[mytopic][LBTRM:10.29.3.42:14400:...][0], 25 bytes
[mytopic][LBTRM:10.29.3.42:14400:...][1], 25 bytes
...
```

Expected output (Example 2 — note XSP transport mapping):
```
XSP receiver created on topic 'mytopic'
Callback runs on XSP thread; NO JVM upcall.
NEW TRANSPORT: LBTRM:10.29.3.42:14400:... -> XSP[0]
[mytopic][LBTRM:10.29.3.42:14400:...][0], 25 bytes
...
```

## Key Points

- **No JVM dependency on the hot path.** The C callback runs on a
  pthread (context thread or XSP thread) that the JVM does not manage.
  JVM safepoints cannot stall it.

- **clientData for application state.** The `NativeLBMReceiverCallback`
  constructor takes a `clientData` long. In a production application,
  use this to pass a pointer to a C struct holding per-receiver state
  (counters, ring-buffer handles, etc.).  See the Concepts Guide for
  the pattern.

- **No event-queue variant.** There is no `LBMEventQueue` overload for
  native callbacks — an event queue is dispatched by a Java thread,
  which would re-introduce safepoint exposure.

- **Thread safety with XSP.** When multiple XSPs are in use, the
  callback can fire concurrently from different threads.  Shared data
  structures must be protected (e.g., MPSC ring buffer).

- **Lifecycle.** Java still owns receiver creation, deletion,
  statistics, and attribute get/set.  Calling `rcv.close()` tears down
  the receiver the same way as a Java-callback receiver.

## Related

- [Native Callback Receivers (Java)](https://ultramessaging.github.io/currdoc/doc/Design/applicationdesignprinciples.html#nativecallbackreceivers)
  — Concepts Guide section with the full feature description,
  constructor signatures, and callback rules.
- [NativeLBMReceiverCallback API reference](https://ultramessaging.github.io/currdoc/doc/JavaAPI/classcom_1_1latencybusters_1_1lbm_1_1NativeLBMReceiverCallback.html)
- [XSP Threading Considerations](https://ultramessaging.github.io/currdoc/doc/Design/applicationdesignprinciples.html#xspthreadingconsiderations)

---

