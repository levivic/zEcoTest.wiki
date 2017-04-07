<!---PACKAGE:ONOS--->
<!---DISTRO:SLES 12 SP2 and RHEL 7.3--->

# Building ONOS 1.9.0

[ONOS](http://onosproject.org/) (Open Network Operating System) is a software defined networking (SDN) OS for service providers that has scalability, high availability, high performance and abstractions to make it easy to create apps and services. The instructions provided below specify the steps to build ONOS 1.9.0 on IBM z Systems for SLES 12 SP2 and RHEL:

### _**General Note:**_
* _A directory \<source root\> will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

## Building ONOS 1.9.0

### Step 1: Install the dependencies

#### Install Java
openjdk-1.8.0, openjdk-1.8.0-devel

#### Install Maven
Following https://github.com/linux-on-ibm-z/docs/wiki/Building-Maven, note that you should replace ibm-java with openjdk 8

#### Install Karaf
```
cd /<source_root>/
git clone https://github.com/apache/karaf.git
cd karaf
git checkout karaf-3.0.8
export MAVEN_OPTS="-Xms1024m -Xmx4096m -Xss4m"
mvn clean install -DskipTests
cd ..
cp karaf/assemblies/apache-karaf/target/apache-karaf-3.0.8.tar.gz .
tar xzvf apache-karaf-3.0.8.tar.gz
```

Make changes to the configuration of Karaf
```
cd apache-karaf-3.0.8
vim etc/org.apache.karaf.features.cfg
```

Locate the `featuresRepositories` and append the following line (will need a comma before appending the text to separate from the previous value)
```
mvn:org.onosproject/onos-features/1.5.0-SNAPSHOT/xml/features
```

#### Build Pre-compiled Protoc artifact of Protobuf
```
cd /<source_root>/
git clone https://github.com/google/protobuf.git
cd protobuf
git checkout v3.0.0
```

Make changes to `autogen.sh`
```diff
@@ -31,7 +31,8 @@ fi
# directory is set up as an SVN external.
if test ! -e gmock; then
   echo "Google Mock not present.  Fetching gmock-1.7.0 from the web..."
-  curl $curlopts -O https://googlemock.googlecode.com/files/gmock-1.7.0.zip
+#  curl $curlopts -O https://googlemock.googlecode.com/files/gmock-1.7.0.zip
+  curl $curlopts -O http://pkgs.fedoraproject.org/repo/pkgs/gmock/gmock-1.7.0.zip/073b984d8798ea1594f5e44d85b20d66/gmock-1.7.0.zip
   unzip -q gmock-1.7.0.zip
   rm gmock-1.7.0.zip
   mv gmock-1.7.0 gmock
```

Prepare s390x patch file, i.e., `/<source_root>/protobuf/s390x.patch`, as following:
```diff
Description: Add support for s390x architecture.
Based on port of Google V8 JavaScript engine to z Systems
Origin: https://github.com/ibmruntimes/v8z

--- a/src/google/protobuf/stubs/platform_macros.h
+++ b/src/google/protobuf/stubs/platform_macros.h
@@ -76,6 +76,13 @@
 #elif defined(__PPC__)
 #define GOOGLE_PROTOBUF_ARCH_PPC 1
 #define GOOGLE_PROTOBUF_ARCH_32_BIT 1
+#elif defined(__s390__) || defined(__s390x__)
+#define GOOGLE_PROTOBUF_ARCH_S390 1
+#if defined(__s390x__)
+#define GOOGLE_PROTOBUF_ARCH_64_BIT 1
+#else
+#define GOOGLE_PROTOBUF_ARCH_32_BIT 1
+#endif
 #elif defined(__GNUC__)
 # if (((__GNUC__ == 4) && (__GNUC_MINOR__ >= 7)) || (__GNUC__ > 4))
 // We fallback to the generic Clang/GCC >= 4.7 implementation in atomicops.h
--- a/src/google/protobuf/stubs/atomicops.h
+++ b/src/google/protobuf/stubs/atomicops.h
@@ -216,6 +216,8 @@ Atomic64 Release_Load(volatile const Ato
 #include <google/protobuf/stubs/atomicops_internals_pnacl.h>
 #elif defined(GOOGLE_PROTOBUF_ARCH_PPC)
 #include <google/protobuf/stubs/atomicops_internals_ppc_gcc.h>
+#elif defined(GOOGLE_PROTOBUF_ARCH_S390)
+#include <google/protobuf/stubs/atomicops_internals_s390_gcc.h>
 #elif (((__GNUC__ == 4) && (__GNUC_MINOR__ >= 7)) || (__GNUC__ > 4))
 #include <google/protobuf/stubs/atomicops_internals_generic_gcc.h>
 #elif defined(__clang__)
--- /dev/null
+++ b/src/google/protobuf/stubs/atomicops_internals_s390_gcc.h
@@ -0,0 +1,148 @@
+// Copyright 2016 the V8 project authors. All rights reserved.
+// Use of this source code is governed by a BSD-style license that can be
+// found in the LICENSE file.
+
+// This file is an internal atomic implementation, use atomicops.h instead.
+
+#ifndef GOOGLE_PROTOBUF_ATOMICOPS_INTERNALS_S390_H_
+#define GOOGLE_PROTOBUF_ATOMICOPS_INTERNALS_S390_H_
+
+namespace google {
+namespace protobuf {
+namespace internal {
+
+inline Atomic32 NoBarrier_CompareAndSwap(volatile Atomic32* ptr,
+                                         Atomic32 old_value,
+                                         Atomic32 new_value) {
+  return (__sync_val_compare_and_swap(ptr, old_value, new_value));
+}
+
+inline Atomic32 NoBarrier_AtomicExchange(volatile Atomic32* ptr,
+                                         Atomic32 new_value) {
+  Atomic32 old_value;
+  do {
+    old_value = *ptr;
+  } while (__sync_bool_compare_and_swap(ptr, old_value, new_value) == false);
+  return old_value;
+}
+
+inline Atomic32 NoBarrier_AtomicIncrement(volatile Atomic32* ptr,
+                                          Atomic32 increment) {
+  return Barrier_AtomicIncrement(ptr, increment);
+}
+
+inline Atomic32 Barrier_AtomicIncrement(volatile Atomic32* ptr,
+                                        Atomic32 increment) {
+  return __sync_add_and_fetch(ptr, increment);
+}
+
+inline Atomic32 Acquire_CompareAndSwap(volatile Atomic32* ptr,
+                                       Atomic32 old_value, Atomic32 new_value) {
+  return NoBarrier_CompareAndSwap(ptr, old_value, new_value);
+}
+
+inline Atomic32 Release_CompareAndSwap(volatile Atomic32* ptr,
+                                       Atomic32 old_value, Atomic32 new_value) {
+  return NoBarrier_CompareAndSwap(ptr, old_value, new_value);
+}
+
+inline void NoBarrier_Store(volatile Atomic32* ptr, Atomic32 value) {
+  *ptr = value;
+}
+
+inline void MemoryBarrier() { __sync_synchronize(); }
+
+inline void Acquire_Store(volatile Atomic32* ptr, Atomic32 value) {
+  *ptr = value;
+  MemoryBarrier();
+}
+
+inline void Release_Store(volatile Atomic32* ptr, Atomic32 value) {
+  MemoryBarrier();
+  *ptr = value;
+}
+
+inline Atomic32 NoBarrier_Load(volatile const Atomic32* ptr) { return *ptr; }
+
+inline Atomic32 Acquire_Load(volatile const Atomic32* ptr) {
+  Atomic32 value = *ptr;
+  MemoryBarrier();
+  return value;
+}
+
+inline Atomic32 Release_Load(volatile const Atomic32* ptr) {
+  MemoryBarrier();
+  return *ptr;
+}
+
+#ifdef GOOGLE_PROTOBUF_ARCH_64_BIT
+inline Atomic64 NoBarrier_CompareAndSwap(volatile Atomic64* ptr,
+                                         Atomic64 old_value,
+                                         Atomic64 new_value) {
+  return (__sync_val_compare_and_swap(ptr, old_value, new_value));
+}
+
+inline Atomic64 NoBarrier_AtomicExchange(volatile Atomic64* ptr,
+                                         Atomic64 new_value) {
+  Atomic64 old_value;
+  do {
+    old_value = *ptr;
+  } while (__sync_bool_compare_and_swap(ptr, old_value, new_value) == false);
+  return old_value;
+}
+
+inline Atomic64 NoBarrier_AtomicIncrement(volatile Atomic64* ptr,
+                                          Atomic64 increment) {
+  return Barrier_AtomicIncrement(ptr, increment);
+}
+
+inline Atomic64 Barrier_AtomicIncrement(volatile Atomic64* ptr,
+                                        Atomic64 increment) {
+  return __sync_add_and_fetch(ptr, increment);
+}
+
+
+inline Atomic64 Acquire_CompareAndSwap(volatile Atomic64* ptr,
+                                       Atomic64 old_value, Atomic64 new_value) {
+  return NoBarrier_CompareAndSwap(ptr, old_value, new_value);
+}
+
+inline Atomic64 Release_CompareAndSwap(volatile Atomic64* ptr,
+                                       Atomic64 old_value, Atomic64 new_value) {
+  return NoBarrier_CompareAndSwap(ptr, old_value, new_value);
+}
+
+inline void NoBarrier_Store(volatile Atomic64* ptr, Atomic64 value) {
+  *ptr = value;
+}
+
+inline void Acquire_Store(volatile Atomic64* ptr, Atomic64 value) {
+  *ptr = value;
+  MemoryBarrier();
+}
+
+inline void Release_Store(volatile Atomic64* ptr, Atomic64 value) {
+  MemoryBarrier();
+  *ptr = value;
+}
+
+inline Atomic64 NoBarrier_Load(volatile const Atomic64* ptr) { return *ptr; }
+
+inline Atomic64 Acquire_Load(volatile const Atomic64* ptr) {
+  Atomic64 value = *ptr;
+  MemoryBarrier();
+  return value;
+}
+
+inline Atomic64 Release_Load(volatile const Atomic64* ptr) {
+  MemoryBarrier();
+  return *ptr;
+}
+
+#endif
+
+}  // namespace internal
+}  // namespace protobuf
+}  // namespace google
+
+#endif  // GOOGLE_PROTOBUF_ATOMICOPS_INTERNALS_S390_H_
--- a/src/Makefile.am
+++ b/src/Makefile.am
@@ -70,6 +70,7 @@ nobase_include_HEADERS =
   google/protobuf/stubs/atomicops_internals_macosx.h            \
   google/protobuf/stubs/atomicops_internals_mips_gcc.h          \
   google/protobuf/stubs/atomicops_internals_pnacl.h             \
+  google/protobuf/stubs/atomicops_internals_s390_gcc.h          \
   google/protobuf/stubs/atomicops_internals_solaris.h           \
   google/protobuf/stubs/atomicops_internals_tsan.h              \
   google/protobuf/stubs/atomicops_internals_x86_gcc.h           \
```

For Red Hat, you need first to 
```
yum install libstdc++-static
```
and note that this from the `rhel-s390x-server-7-optional` repo on RHEL, so you need to get it configured first.

Then,
```
git apply s390x.patch
./autogen.sh
./configure
make
make install
ldconfig
```

Then make the following changes to `./protoc-artifacts/build-protoc.sh`
```diff
@@ -73,6 +73,8 @@ checkArch ()
         assertEq $format "elf32-i386" $LINENO
       elif [[ "$ARCH" == x86_64 ]]; then
         assertEq $format "elf64-x86-64" $LINENO
+      elif [[ "$ARCH" == s390x ]]; then
+        assertEq $format "elf64-s390" $LINENO
       else
         fail "Unsupported arch: $ARCH"
       fi
@@ -116,6 +118,8 @@ checkDependencies ()
       white_list="linux-gate\.so\.1\|libpthread\.so\.0\|libm\.so\.6\|libc\.so\.6\|ld-linux\.so\.2"
     elif [[ "$ARCH" == x86_64 ]]; then
       white_list="linux-vdso\.so\.1\|libpthread\.so\.0\|libm\.so\.6\|libc\.so\.6\|ld-linux-x86-64\.so\.2"
+    elif [[ "$ARCH" == s390x ]]; then
+      white_list="linux-vdso64\.so\.1\|libpthread\.so\.0\|libm\.so\.6\|libc\.so\.6\|ld64\.so\.1\|libz\.so\.1"
     fi
   elif [[ "$OS" == osx ]]; then
     dump_cmd='otool -L '"$1"' | fgrep dylib'
@@ -179,6 +183,8 @@ elif [[ "$(uname)" == Linux* ]]; then
       CXXFLAGS="$CXXFLAGS -m64"
     elif [[ "$ARCH" == x86_32 ]]; then
       CXXFLAGS="$CXXFLAGS -m32"
+    elif [[ "$ARCH" == s390x ]]; then
+      CXXFLAGS="$CXXFLAGS -m64"
     else
       fail "Unsupported arch: $ARCH"
     fi
```

Then
```
cd protoc-artifacts
./build-protoc.sh linux s390x protoc
cd target
mvn install:install-file -DgroupId=com.google.protobuf -DartifactId=protoc -Dversion=3.0.0 -Dclassifier=linux-s390_64 -Dpackaging=exe -Dfile=./protoc.exe
```

#### Prepare `protoc-gen-grpc-java`
```
cd /<source_root>/
git clone https://github.com/grpc/grpc-java.git
cd grpc-java
git checkout v1.0.0
```

Make changes to `./compiler/build.gradle`
```diff
@@ -47,6 +47,7 @@ model {
       }
     }
     gcc(Gcc) {
+      target("unknown")
     }
     clang(Clang) {
     }
@@ -59,6 +60,7 @@ model {
     x86_64 {
       architecture "x86_64"
     }
+    unknown {}
   }

   components {
@@ -67,6 +69,8 @@ model {
         // If arch is not within the defined platforms, we do not specify the
         // targetPlatform so that Gradle will choose what is appropriate.
         targetPlatform arch
+      } else{
+        targetPlatform "unknown"
       }
       baseName "$protocPluginBaseName"
     }
```

Make changes to `./compiler/check-artifact.sh`
```diff
@@ -59,6 +59,8 @@ checkArch ()
         assertEq $format "elf32-i386" $LINENO
       elif [[ "$ARCH" == x86_64 ]]; then
         assertEq $format "elf64-x86-64" $LINENO
+      elif [[ "$ARCH" == s390x ]]; then
+        assertEq $format "elf64-s390" $LINENO
       else
         fail "Unsupported arch: $ARCH"
       fi
@@ -103,6 +105,8 @@ checkDependencies ()
       white_list="linux-gate\.so\.1\|libpthread\.so\.0\|libm\.so\.6\|libc\.so\.6\|ld-linux\.so\.2"
     elif [[ "$ARCH" == x86_64 ]]; then
       white_list="linux-vdso\.so\.1\|libpthread\.so\.0\|libm\.so\.6\|libc\.so\.6\|ld-linux-x86-64\.so\.2"
+    elif [[ "$ARCH" == s390x ]]; then
+      white_list="linux-vdso64\.so\.1\|libpthread\.so\.0\|libm\.so\.6\|libc\.so\.6\|ld64\.so\.1\|libz\.so\.1" -----------------------sles
     fi
   elif [[ "$OS" == osx ]]; then
     dump_cmd='otool -L '"$1"' | fgrep dylib'
```

Then
```
cd compiler
../gradlew java_pluginExecutable
mvn install:install-file -DgroupId=io.grpc -DartifactId=protoc-gen-grpc-java -Dversion=1.0.0 -Dclassifier=linux-s390_64 -Dpackaging=exe -Dfile=build/exe/java_plugin/protoc-gen-grpc-java
```

#### Build thrift compiler
```
cd /<source_root>/
git clone https://github.com/apache/thrift.git
cd thrift
git checkout 0.9.3
zypper install automake bison flex gcc-c++ git libevent-devel libopenssl-devel libtool make pkg-config ----------------------------sles
yum install automake bison flex gcc-c++ git libevent-devel openssl libtool make pkgconfig  ----------------------rhel
./bootstrap
./configure
make
```

#### Install Openjfx
Copy Javafx the following libraries from Unbuntu 
```
/usr/lib/jvm/java-8-openjdk-s390x/jre/lib/s390x/libjfxwebkit.so
/usr/lib/jvm/java-8-openjdk-s390x/jre/lib/s390x/libjfxmedia.so
/usr/lib/jvm/java-8-openjdk-s390x/jre/lib/ext/jfxrt.jar
/usr/lib/jvm/java-8-openjdk-s390x/jre/lib/jfxswt.jar
```

to SLES
```
/usr/lib64/jvm/java-1.8.0-openjdk-1.8.0/jre/lib/s390x/libjfxwebkit.so
/usr/lib64/jvm/java-1.8.0-openjdk-1.8.0/jre/lib/s390x/libjfxmedia.so
/usr/lib64/jvm/java-1.8.0-openjdk-1.8.0/jre/lib/ext/jfxrt.jar
/usr/lib64/jvm/java-1.8.0-openjdk-1.8.0/jre/lib/jfxswt.jar
```

#### Install JNA
For Ubuntu
```
apt-get install libjna-java
```

For SLES
```
zypper install libX11-6 libX11-devel libXt6 libXt-devel ant-junit
cd /<source_root>
git clone https://github.com/java-native-access/jna.git
cd jna
git checkout 4.2.2
```
make changes to following files:
```diff
diff --git a/build.xml b/build.xml
index c74927b..7cef6f9 100644
--- a/build.xml
+++ b/build.xml
@@ -184,6 +184,7 @@
           <equals arg1="${sun.arch.data.model}" arg2="64" trim="true"/>
           <equals arg1="${com.ibm.vm.bitmode}" arg2="64" trim="true"/>
           <os arch="x86_64"/>
+          <os arch="s390x"/>
           <os arch="amd64"/>
           <os arch="em64t"/>
           <os arch="sparcv9"/>
@@ -228,6 +229,9 @@
     <condition property="jre.arch" value="ppc64">
       <matches pattern="(powerpc64|power64)" string="${os.arch}"/>
     </condition>
+    <condition property="jre.arch" value="s390x">
+      <matches pattern="s390x" string="${os.arch}"/>
+    </condition>
     <property name="jre.arch" value="${os.arch}"/>
     <condition property="os.prefix" value="linux-${jre.arch}">
       <os name="Linux"/>
@@ -424,6 +428,8 @@ com/sun/jna/linux-ia64/libjnidispatch.so;
 processor=ia64;osname=linux,
 com/sun/jna/linux-sparcv9/libjnidispatch.so;
 processor=sparcv9;osname=linux,
+com/sun/jna/linux-s390x/libjnidispatch.so;
+processor=s390x;osname=linux,

 com/sun/jna/freebsd-x86/libjnidispatch.so;
 processor=x86;osname=freebsd,
@@ -477,6 +483,9 @@ osname=macosx;processor=x86;processor=x86-64;processor=ppc
       <zipfileset src="${lib.native}/linux-ppc64le.jar"
                   includes="*jnidispatch*"
                   prefix="com/sun/jna/linux-ppc64le"/>
+      <zipfileset src="${lib.native}/linux-s390x.jar"
+                  includes="*jnidispatch*"
+                  prefix="com/sun/jna/linux-s390x"/>
       <zipfileset src="${lib.native}/linux-sparcv9.jar"
                   includes="*jnidispatch*"
                   prefix="com/sun/jna/linux-sparcv9"/>
@@ -612,6 +621,7 @@ osname=macosx;processor=x86;processor=x86-64;processor=ppc
     <copy file="${lib.native}/out-of-date.jar" tofile="${lib.native}/linux-ppc64.jar" overwrite="true"/>
     <copy file="${lib.native}/out-of-date.jar" tofile="${lib.native}/linux-ppc64le.jar" overwrite="true"/>
     <copy file="${lib.native}/out-of-date.jar" tofile="${lib.native}/linux-sparcv9.jar" overwrite="true"/>
+    <copy file="${lib.native}/out-of-date.jar" tofile="${lib.native}/linux-s390x.jar" overwrite="true"/>
     <copy file="${lib.native}/out-of-date.jar" tofile="${lib.native}/freebsd-x86.jar" overwrite="true"/>
     <copy file="${lib.native}/out-of-date.jar" tofile="${lib.native}/freebsd-x86-64.jar" overwrite="true"/>
     <copy file="${lib.native}/out-of-date.jar" tofile="${lib.native}/openbsd-x86.jar" overwrite="true"/>
diff --git a/native/Makefile b/native/Makefile
index 5da5b60..65556ba 100644
--- a/native/Makefile
+++ b/native/Makefile
@@ -337,6 +337,10 @@ ifeq ($(ARCH),i386)
   CC += -m32
   LD += -m32
 endif
+ifeq ($(ARCH),s390x)
+  CC += -m64
+  LD += -m64
+endif
 endif
 endif
diff --git a/src/com/sun/jna/NativeLibrary.java b/src/com/sun/jna/NativeLibrary.java
index d60fce9..ce77791 100644
--- a/src/com/sun/jna/NativeLibrary.java
+++ b/src/com/sun/jna/NativeLibrary.java
@@ -917,6 +917,9 @@ public class NativeLibrary {
             cpu = "arm";
             libc = "-gnueabi";
         }
+        else if (Platform.isS390x()) {
+            cpu = "s390x";
+        }

         return cpu + kernel + libc;
     }
diff --git a/src/com/sun/jna/Platform.java b/src/com/sun/jna/Platform.java
index d826abc..208c852 100644
--- a/src/com/sun/jna/Platform.java
+++ b/src/com/sun/jna/Platform.java
@@ -179,7 +179,8 @@ public final class Platform {
             || "ia64".equals(ARCH)
             || "ppc64".equals(ARCH) || "ppc64le".equals(ARCH)
             || "sparcv9".equals(ARCH)
-            || "amd64".equals(ARCH)) {
+            || "amd64".equals(ARCH)
+            || "s390x".equals(ARCH)) {
             return true;
         }
         return Native.POINTER_SIZE == 8;
@@ -192,6 +193,13 @@ public final class Platform {
         return false;
     }

+    public static final boolean isS390x() {
+        if (ARCH.startsWith("s390x")) {
+            return true;
+        }
+        return false;
+    }
+
     public static final boolean isPPC() {
         if (ARCH.startsWith("ppc")) {
             return true;
```
Then
```
ant
cp build/native-linux-s390x/libjnidispatch.so /usr/lib64/jvm/java/jre/lib/s390x/
cp build/jna.jar /usr/share/java
```

### Step 2: Building ONOS
```
cd /<source_root>/
git clone https://gerrit.onosproject.org/onos
cd onos
git checkout 1.9.0
```

Make changes to `./tools/dev/bash_profile`, Note make change to the java home for RHEL7
```diff
@@ -13,13 +13,15 @@ if [ -z "${JAVA_HOME}" ]; then
         export JAVA_HOME="/usr/lib/jvm/java-8-oracle"
     elif [ -d /usr/lib/jvm/java-8-openjdk-amd64 ]; then
         export JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64"
+    elif [ -d /usr/lib64/jvm/java ]; then
+        export JAVA_HOME="/usr/lib64/jvm/java" ---------------------------------------------------sles
     fi
fi

-export MAVEN=${MAVEN:-˜/Applications/apache-maven-3.3.9}
+export MAVEN=${MAVEN:-/<source_root>/maven}

export KARAF_VERSION=${KARAF_VERSION:-3.0.8}
-export KARAF_ROOT=${KARAF_ROOT:-˜/Applications/apache-karaf-$KARAF_VERSION}
+export KARAF_ROOT=${KARAF_ROOT:-/<source_root>/apache-karaf-3.0.8}
export KARAF_LOG=$KARAF_ROOT/data/log/karaf.log

# Setup a path
@@ -216,8 +218,8 @@ function cell {
     *)
         [ ! -f $ONOS_ROOT/tools/test/cells/$1 ] && echo "No such cell: $1" >&2 && return 1
         clearCell
-        export ONOS_USER=${ONOS_USER:-sdn}
-        export ONOS_GROUP=${ONOS_GROUP:-sdn}
+        export ONOS_USER=${ONOS_USER:-root}
+        export ONOS_GROUP=${ONOS_GROUP:-root}
         export ONOS_WEB_USER=${ONOS_WEB_USER:-onos}
         export ONOS_WEB_PASS=${ONOS_WEB_PASS:-rocks}
         export ONOS_CELL=$1
```

Make changes to `./protocols/netconf/ctl/src/main/java/org/onosproject/netconf/ctl/NetconfSessionImpl.java`
```diff
@@ -116,9 +116,9 @@ public class NetconfSessionImpl implements NetconfSession {
             int connectTimeout = NetconfControllerImpl.netconfConnectTimeout;

             try {
-                netconfConnection.connect(null, 1000 * connectTimeout, 1000 * connectTimeout);
+                netconfConnection.connect(null, 10000 * connectTimeout, 10000 * connectTimeout);
             } catch (IOException e) {
```

Then build ONOS
```
mvn clean
mkdir -p /<source_root>/onos/protocols/bmv2/thrift-api/target/thrift-compiler/
cp /<source_root>/thrift/compiler/cpp/thrift /<source_root>/onos/protocols/bmv2/thrift-api/target/thrift-compiler/thrift-linux-s390_64.exe
export MAVEN_OPTS="-Xms1024m -Xmx4096m -Xss4m"
ulimit -c unlimited
mvn install
export PATH=$PATH:/<source_root>/onos/tools/test/bin:/<source_root>/onos/tools/build
```
