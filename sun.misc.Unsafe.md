## [The infamous sun.misc.Unsafe explained](http://www.mydailyjava.blogspot.no/2013/12/sunmiscunsafe.html)

CRL - low-level programming 을 위해 unsafe code 를 작성할 수 있도록 함.

JVM - JNI 를 사용하던가, Unsafe 를 사용해서 java 로 programming.

* 권장되진 않지만, [objenesis](https://github.com/easymock/objenesis), [kryo](https://github.com/EsotericSoftware/kryo)에서 사용하고 있음.
* java9 에서 public api 공개예정.

Unsafe 는 JVM 내부에서 사용하기 위한 클래스.
```java
// Unsafe.getUnsafe() 를 호출할 경우, security check 수행.
public static Unsafe getUnsafe() {
  // sun.reflect.Reflection 역시 private class
  // index 0 : Reflection class
  // index 1 : Unsafe#getUnsafe() 와 같이 호출한다고 가정할때, Unsafe class 임.
  Class cc = sun.reflect.Reflection.getCallerClass(2);
  // Unsafe 는 rt.jar 에 있으며, bootstrap classloader 에 의해 로딩됨.
  // bootstrap classloader 는 getClassLoader() 에서 null 을 리턴해야함.
  if (cc.getClassLoader() != null)
    throw new SecurityException("Unsafe");
  return theUnsafe;
}
```
`–Xbootclasspath` 옵션으로 클래스를 로더를 바꿀 수 있지만, 추가 작업이 까다로움.
```java
// 그냥 exception 을 consume 하면 됨.
@Test(expected = SecurityException.class)
public void testSingletonGetter() throws Exception {
  Unsafe.getUnsafe();
}
```

[java classloader hierarchy](https://sites.google.com/site/sureshdevang/java-classloader-hierarchy)