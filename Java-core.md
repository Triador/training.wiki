## Чем отличается JRE, JDK и JVM?
* **JRE(Java Runtime Environment)** - минимальная реализация виртуальной машины, необходимая для исполнения Java приложений, без компилятора и других средств разработки. Состоит из виртуальной машины и библиотеки Java-классов.
* **JDK(Java Development Kit)** - комплект разработчика Java приложений, включающий в себя Java компилятор(javac), стандартные Java библиотеки, примеры, документацию, различные утилиты и исполняющую систему Java(JRE).
* **Java Virtual Machine (JVM)** is the heart of java programming language. JVM is responsible for converting byte code into machine readable code. JVM is not platform independent, thats why you have different JVM for different operating systems. We can customize JVM with Java Options, such as allocating minimum and maximum memory to JVM. It’s called virtual because it provides an interface that doesn’t depend on the underlying OS.
Виртуальная Java машина является сердцем языка java. JVM отвечает за преобразование байт кода в машинный, она не является платформонезависимой и поэтому для разных операционных систем мы имеем разные JVM. Мы можем настроить JVM при помощи Java опций, таких как выделения минимума и максимума памяти для JVM. Виртуальной она называется, потому что предоставляет интерфейс, который не зависит от операционной системы под которой она работает.

## Опишите модификаторы доступа в Java.
* **private** - используется во внутренних классах, конструкторах, полях и методах. Доступен только в текущем классе.
* **default(package-private)** - используется в классах, внутренних классах, конструкторе, интерфейсах, полях и методах. Доступен на уровне пакета.
* **protected** - используется во внутренних классах, конструкторах, методах и полях. Доступен на уровне пакета и в иерархии наследования.
* **public** - используется в классах, внутренних классах, конструкторах, интерфейсах, полях и методах. Доступен всем.

