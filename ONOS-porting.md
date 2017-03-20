For testing, you need jna with s390x support, meaning you have to port jna. The JNA from the ubuntu distro doesn't have libjnidispatch.so, so we need to build oursleves.

```
git clone https://github.com/java-native-access/jna.git
cd jna
git checkout 4.2.2
```

Make changes to the following files:
```diff
diff --git a/build.xml b/build.xml
index c74927b..c5f28c7 100644
--- a/build.xml
+++ b/build.xml
@@ -191,6 +191,7 @@
           <os arch="ppc64le"/>
           <os arch="ia64"/>
           <os arch="aarch64"/>
+          <os arch="s390x"/>
         </or>
       </and>
     </condition>
@@ -213,6 +214,9 @@
     <condition property="jre.arch" value="x86-64">
       <matches pattern="(x86_64|amd64|em64t)" string="${os.arch}"/>
     </condition>
+    <condition property="jre.arch" value="s390x">
+      <matches pattern="(s390x)" string="${os.arch}"/>
+    </condition>
     <condition property="jre.arch" value="ppc">
       <matches pattern="(powerpc|power)" string="${os.arch}"/>
     </condition>
@@ -424,6 +428,8 @@ com/sun/jna/linux-ia64/libjnidispatch.so;
processor=ia64;osname=linux,
com/sun/jna/linux-sparcv9/libjnidispatch.so;
processor=sparcv9;osname=linux,
+com/sun/jna/linux-s390x/libjnidispatch.so;
+processor=s390x;osname=linux,

com/sun/jna/freebsd-x86/libjnidispatch.so;
processor=x86;osname=freebsd,
@@ -480,6 +486,9 @@ osname=macosx;processor=x86;processor=x86-64;processor=ppc
       <zipfileset src="${lib.native}/linux-sparcv9.jar"
                   includes="*jnidispatch*"
                   prefix="com/sun/jna/linux-sparcv9"/>
+      <zipfileset src="${lib.native}/linux-s390x.jar"
+                  includes="*jnidispatch*"
+                  prefix="com/sun/jna/linux-s390x"/>
       <zipfileset src="${lib.native}/sunos-x86.jar"
                   includes="*jnidispatch*"
                   prefix="com/sun/jna/sunos-x86"/>
@@ -610,6 +619,7 @@ osname=macosx;processor=x86;processor=x86-64;processor=ppc
     <copy file="${lib.native}/out-of-date.jar" tofile="${lib.native}/linux-ia64.jar" overwrite="true"/>
     <copy file="${lib.native}/out-of-date.jar" tofile="${lib.native}/linux-ppc.jar" overwrite="true"/>
     <copy file="${lib.native}/out-of-date.jar" tofile="${lib.native}/linux-ppc64.jar" overwrite="true"/>
+    <copy file="${lib.native}/out-of-date.jar" tofile="${lib.native}/linux-s390x.jar" overwrite="true"/>
     <copy file="${lib.native}/out-of-date.jar" tofile="${lib.native}/linux-ppc64le.jar" overwrite="true"/>
     <copy file="${lib.native}/out-of-date.jar" tofile="${lib.native}/linux-sparcv9.jar" overwrite="true"/>
     <copy file="${lib.native}/out-of-date.jar" tofile="${lib.native}/freebsd-x86.jar" overwrite="true"/>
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
index d826abc..824fb93 100644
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
@@ -221,6 +229,9 @@ public final class Platform {
         else if ("x86_64".equals(arch) || "amd64".equals(arch)) {
             arch = "x86-64";
         }
+        else if ("s390x".equals(arch)) {
+            arch = "s390x";
+        }
        // Work around OpenJDK mis-reporting os.arch
        // https://bugs.openjdk.java.net/browse/JDK-8073139
        if ("ppc64".equals(arch) && "little".equals(System.getProperty("sun.cpu.endian"))) {
```

====
```
apt-get update
apt-get install wget rpm2cpio openjdk-8-jdk git

wget ftp://rpmfind.net/linux/fedora-secondary/releases/25/Everything/s390x/os/Packages/j/jna-4.2.2-1.fc25.s390x.rpm
apt-get install rpm2cpio
rpm2cpio jna-4.2.2-1.fc25.s390x.rpm | cpio -i --make-directories
cp usr/lib64/jna/libjnidispatch.so /usr/lib/jvm/java-8-openjdk-s390x/jre/lib/s390x
cp usr/share/java/jna.jar /usr/share/java

cd /<source_root>/
git clone https://github.com/opennetworkinglab/onos.git
cd onos
git checkout 1.9.0
export ONOS_ROOT=/<source_root>/onos
source $ONOS_ROOT/tools/dev/bash_profile
$ONOS_ROOT/tools/build/onos-buck build onos --show-output
```
=====

Build from scratch
https://wiki.onosproject.org/display/ONOS/ONOS+from+Scratch#ONOSfromScratch-2.Installrequiredsoftware

```
apt-get update
apt-get install wget rpm2cpio openjdk-8-jdk git openjfx

wget ftp://rpmfind.net/linux/fedora-secondary/releases/25/Everything/s390x/os/Packages/j/jna-4.2.2-1.fc25.s390x.rpm
apt-get install rpm2cpio
rpm2cpio jna-4.2.2-1.fc25.s390x.rpm | cpio -i --make-directories
cp usr/lib64/jna/libjnidispatch.so /usr/lib/jvm/java-8-openjdk-s390x/jre/lib/s390x
cp usr/share/java/jna.jar /usr/share/java
```

Get Maven
```
apt-get install maven
```

Get Karaf
```
cd /<source_root>/
wget http://apache.forsale.plus/karaf/3.0.8/apache-karaf-3.0.8-src.tar.gz
tar zxcf apache-karaf-3.0.8-src.tar.gz
cd apache-karaf-3.0.8/src
mvn
```

After building Karaf,
```
cd /<source_root>/
mkdir karaf-3.0.8
cp -r apache-karaf-3.0.8/assemblies/features/framework/src/main/resources/resources/* karaf-3.0.8
rsync -a apache-karaf-3.0.8/assemblies/features/framework/src/main/filtered-resources/resources/* karaf-3.0.8
```

Make changes to karaf
```
cd karaf-3.0.8
vim etc/org.apache.karaf.features.cfg
```

Locate the `featuresRepositories` and append the following line (will need a comma before appending the text to separate from the previous value)
```
mvn:org.onosproject/onos-features/1.5.0-SNAPSHOT/xml/features
```

Build ONOS
```
cd /<source_root>/
git clone https://gerrit.onosproject.org/onos
cd onos
```

Make changes
```diff
diff --git a/tools/dev/bash_profile b/tools/dev/bash_profile
index 3994f3e..e89939f 100644
--- a/tools/dev/bash_profile
+++ b/tools/dev/bash_profile
@@ -11,15 +11,16 @@ if [ -z "${JAVA_HOME}" ]; then
         export JAVA_HOME=$(/usr/libexec/java_home -v 1.8)
     elif [ -d /usr/lib/jvm/java-8-oracle ]; then
         export JAVA_HOME="/usr/lib/jvm/java-8-oracle"
-    elif [ -d /usr/lib/jvm/java-8-openjdk-amd64 ]; then
-        export JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64"
+    elif [ -d /usr/lib/jvm/java-8-openjdk-s390x ]; then
+        export JAVA_HOME="/usr/lib/jvm/java-8-openjdk-s390x"
     fi
fi

-export MAVEN=${MAVEN:-˜/Applications/apache-maven-3.3.9}
+export MAVEN=${MAVEN:-/usr/share/maven}

export KARAF_VERSION=${KARAF_VERSION:-3.0.8}
-export KARAF_ROOT=${KARAF_ROOT:-˜/Applications/apache-karaf-$KARAF_VERSION}
+#export KARAF_ROOT=${KARAF_ROOT:-˜/Applications/apache-karaf-$KARAF_VERSION}
+export KARAF_ROOT=${KARAF_ROOT:-/<source_root>/karfa-3.0.8
export KARAF_LOG=$KARAF_ROOT/data/log/karaf.log

# Setup a path
@@ -216,8 +217,8 @@ function cell {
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

diff --git a/protocols/netconf/ctl/src/main/java/org/onosproject/netconf/ctl/NetconfSessionImpl.java b/protocols/netconf/ctl/src/main/java/org/onosproject/netconf/ctl/NetconfSessionImpl.java
index 07f7c98..d67707c 100644
--- a/protocols/netconf/ctl/src/main/java/org/onosproject/netconf/ctl/NetconfSessionImpl.java
+++ b/protocols/netconf/ctl/src/main/java/org/onosproject/netconf/ctl/NetconfSessionImpl.java
@@ -116,9 +116,9 @@ public class NetconfSessionImpl implements NetconfSession {
             int connectTimeout = NetconfControllerImpl.netconfConnectTimeout;

             try {
-                netconfConnection.connect(null, 1000 * connectTimeout, 1000 * connectTimeout);
+                netconfConnection.connect(null, 10000 * connectTimeout, 10000 * connectTimeout);
             } catch (IOException e) {

diff --git a/protocols/bmv2/pom.xml b/protocols/bmv2/pom.xml
index a6ab1c1..16905db 100644
--- a/protocols/bmv2/pom.xml
+++ b/protocols/bmv2/pom.xml
@@ -29,12 +29,10 @@

     <modules>
         <module>api</module>
-        <module>ctl</module>
-        <module>thrift-api</module>
     </modules>

     <packaging>pom</packaging>

     <description>BMv2 protocol subsystem</description>
```

Build the pre-compiled protoc artifacts of Protobuf for s390x,
```
cd /<source_root>/
git clone https://github.com/google/protobuf.git
cd protobuf
git checkout v3.0.0
```
Make changes to `autogen.sh`
```diff
diff --git a/autogen.sh b/autogen.sh
index 5b4c29f..38b5d09 100755
--- a/autogen.sh
+++ b/autogen.sh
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
Apply s390x patch file as following:
```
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
Copy the patch file to `/<source_root>/protobug/`,
Then
```
git appy s390x.patch
./autogen.sh
./configure
make
```
Then
```
cd protoc-artifacts
```
Make following changes
```diff
diff --git a/protoc-artifacts/build-protoc.sh b/protoc-artifacts/build-protoc.sh
index 328d673..66ae157 100755
--- a/protoc-artifacts/build-protoc.sh
+++ b/protoc-artifacts/build-protoc.sh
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
+      white_list="linux-vdso64\.so\.1\|libpthread\.so\.0\|libm\.so\.6\|libc\.so\.6\|ld64\.so\.1"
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
./build-protoc.sh linux s390x protoc
cd target
mvn install:install-file -DgroupId=com.google.protobuf -DartifactId=protoc -Dversion=3.0.0 -Dclassifier=linux-s390_64 -Dpackaging=exe -Dfile=./protoc.exe
```

Prepare `protoc-gen-grpc-java`
```
cd /<source_root>/
git clone https://github.com/grpc/grpc-java.git
cd grpc-java
git checkout v1.0.0
```
Make changes to
```diff
diff --git a/compiler/build.gradle b/compiler/build.gradle
index 7e116d4..603601a 100644
--- a/compiler/build.gradle
+++ b/compiler/build.gradle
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
diff --git a/compiler/check-artifact.sh b/compiler/check-artifact.sh
index a915e2a..1192cfa 100755
--- a/compiler/check-artifact.sh
+++ b/compiler/check-artifact.sh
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
+      white_list="linux-vdso64\.so\.1\|libpthread\.so\.0\|libm\.so\.6\|libc\.so\.6\|ld64\.so\.1"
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

Then
```
export MAVEN_OPTS="-Xms1024m -Xmx4096m -Xss4m"
ulimit -c unlimited
mvn clean install
```

if there is an error, to resume
```
mvn -e org.apache.maven.plugins:maven-surefire-plugin:2.19.1:test -rf :onos-netconf-ctl
mvn -rf :onos-netconf-ctl clean install
```