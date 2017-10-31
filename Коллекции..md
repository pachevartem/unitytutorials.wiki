### Цикл foreach

Начнем с примера итерации по простому массиву:

~~~
int[] ia = new int[] { 10, 12, 11, 28};

foreach (int i in ia)
{
    Debug.Log(i.ToString());
}

~~~


&nbsp;

Потом предложить итерацию по гаражу:

~~~
public class Car {
    public string Name;

    public Car(string _name) {
        Name = _name;
    }
}


public class Garage {
    private Car[] cars = new Car[4];

    public Garage() {
        cars[0] = new Car("Golf");
        cars[1] = new Car("Toyota");
        cars[2] = new Car("BMW");
        cars[3] = new Car("ZAZ");
    }
} 


...

Garage my_garage = new Garage();

foreach (Car c in my_garage)
	Debug.Log( c.Name );
	
~~~

<br/>
При попытке выполнить последний код компиллятор выдаст ***ошибку***, сказав о том, что в классе не реализован метод GetEnumerator().


<br/>
### Интерфейс IEnumerable

~~~
public interface IEnumerable {
	IEnumerator GetEnumerator();
}


public interface IEnumerator {
	bool MoveNext();
	object Current { get; }
	void Reset();
}
~~~
<br/>
давайте модифицируем наш класс **Garage**:

~~~

public class Garage : IEnumerable {
    private Car[] cars = new Car[4];

    public Garage() {
        cars[0] = new Car("Golf");
        cars[1] = new Car("Toyota");
        cars[2] = new Car("BMW");
        cars[3] = new Car("ZAZ");
    }
    
    
    public IEnumerator GetEnumerator() {
    	return cars.GetEnumerator();
    }
} 

~~~
<br/>

Теперь мы можем выполнить код:

~~~

foreach (Car c in my_garage)
	Debug.Log( c.Name );
	
~~~
<br/>

### Ключевое слово yield

Рассказать при итератор (это член,который указывает как должны возвращаться внутренние элементы контейнера при испольовании foreach)

Модифицируем наш класс:

~~~

public IEnumerator GetEnumerator() {
	foreach (Car c in cars)
	{
		yield return c;
	}
}

~~~

**yield return** - запоминает этап выполнения цикла и при следующем вызове код продолжится вполняться с этого места.

Нам не обязательно использовать foreach. Можем переписать код следующим образом:

 ~~~
 
 public IEnumerator GetEnumerator() {

	yield return c[0];
	yield return c[1];
	yield return c[2];
	yield return c[3];
	
}
 
 ~~~

<br/>

### Построение именованного итератора

Смысл в том, что конструкция yield return может вызываться в любом методе класса, а не только в GetEnumerator().

Для этого метод должен возвращать тип IEnumerable и может принимать любое количество параметров.

Добавим в наш класс новый метод:

~~~

public IEnumerable GetCars(bool inverse) {
	
	if ( inverse ) {
	
		for	(int i = cars.Length-1; i >= 0; i--) {
			yield return cars[i];
		}
	
	} else {
	
		for	(int i = 0; i < cars.Length; i++) {
			yield return cars[i];
		}
	
	}
}

~~~

Затем, в коде программы:

~~~

...

foreach(Car c in my_garage.GetCars(true))
{
	Debug.Log(c.Name);
}


~~~




<br/>

### Коллекции и обобщения

Базовым контейнером для хранения данныя является массив.

У массива есть недостатки:

* фиксированный размер
* сложность манипуляции данными
* невозможность дополнительных операций

<br/>
Для преодоления ограничений простых массивов в языке С# существуют два пространства имен:

* System.Collections
* System.Collections.Generic

Необобщенные коллекции в основном предназначены для оперирования с System.Object и таким образом являются слабо типизированными контейнерами.
В противоположность им обобщенные коллекции являются более безопасны из-за необходимости указывать "тип типа".


<br/>
### System.Collections

Данное пространство имен содержит следующие полезные классы:

* ArrayList
* Hashtable
* Queue
* BitArray
* SortedList
* Stack



<br/>
### Arraylist

Пример работы:

~~~

ArrayList al = new ArrayList();

al.Add( "Golf" );
al.Add( "Toyota" );

al.AddRange( new string[] {"BMW", "ZAZ"} );

al.Sort();

foreach (string s in al) {
    Debug.Log(s);
}


~~~


<br/>
### Hashtable

Пример работы

<br/>
### Queue

Пример работы

<br/>

### Упаковка и распаковка. Производительность.

Недостатки необобщенных коллекций:

* низкая производительность при работе с простыми типами данных
* небезопасная работа с типами

Один из источников низкой производительности - две категории данных (те которые храняться в стеке и те, которые храняться в куче)

Для перобразования одного типа в другой используется механизм, который называется упаковка (и распаковка).

~~~

object PackVar(int i) {
	object result = i; 		// промежуточная переменная result для 
	return result;			// ясности
}

~~~

Упаковку можно определить как процесс явного присваивания типа значения переменной System.Object

Противоположная операция называется распаковкой.

~~~

int PackVar(System.Object value) {
	int result = value; 		// промежуточная переменная result для 
	return result;				// ясности
}

~~~

Может показаться, что операции упаковки и распаковки имеют чисто акакдемический интерес, однако на самом деле они непосредственно используются в обощенных коллекциях.

Рассмотрим пример:

~~~

ArrayList my_ints = new ArrayList();

//упаковка
my_ints.Add(10);
my_ints.Add(12);
my_ints.Add(8);
my_ints.Add(2);


...
//распаковка
ini i = (int)my_ints[1];


~~~


Чтобы понять откуда проблемы с производительностью нужно рассмотреть алгоритм:

1. Новый объект должен быть размещен в куче
1. Значение данных, находящихся в стеке, должно быть передано в выделенное место в памяти
1. При распаковке объекта, значение должно быть передано обратно в стек
1. Неиспользуемый объект в куче будет, в последствии, удален сборщиком мусора


<br/>

Проблема с безопасностью типа

~~~

ArrayList my_ints = new ArrayList();

my_ints.Add(10);
my_ints.Add("12");
my_ints.Add(8.6f);
my_ints.Add(new Car("Golf"));


~~~

Иногда такая гибкость нужна, но часто это место для потенциальной ошибки.

Эту проблему можно решить завернув ArrayList внутрь специального класса, принимающий определенный тип на входе для методов Add, Insert, Sort и прочих.

<br/>

### Обобщенные коллекции

В случае использования классов обобщенных коллекций эти проблемы исчезают, в том числе и проблемы с упаковкой/распаковкой.

~~~

List<int> my_list = new List<int>();

my_list.Add(10);
my_list.Add(12);
my_list.Add(16);
my_list.Add(100);


~~~
<br/>

Краткий перечень преимуществ обобщенных коллекций:

1. Выше производительность за счет отсутсвия затрат на упаковку/распаковку
2. Обобщения безопасны, так как могут принимать значения только укзанного типа
3. Обобщения значительно сокращают потребность в специальных необобщенных коллециях



<br/>

### Параметры обобщенных типов

Параметр типа уакзывается в общем виде как \<T\>.

Таким образом IEnumerable<T> читается как IEnumerable класса Т.

~~~

List<int> my_list = new List<int>();


~~~

Читается как List<> объектов Т, где Т тип int.



<br/>

### System.Collections.Generic

Пространство System.Collections.Generic содержит следующие классы:

* Dictionary<TKey, TValue>
* LinkedList<T>
* List<T>
* Queue<T>
* SortedDictionary<TKey, TValue>
* SortedSet<T>
* Stack<T>


<br/>

### Синтаксис инициализации коллекций

~~~

//инициализация массива
int[] my_array = {0, 2, 4, 8};

//инициализация ArrayList c числовыми данными
ArrayList alist = new ArrayList {0, 2, 4, 8};

//инициализация обобщенного списка
List<int> my_list = new List<int> {0, 2, 4, 8};


~~~



<br/>

### List

~~~

List<Car> my_garage = new List<Car>() {

	new Car("Golf"),
	new Car("Toyota"),
	new Car("BMW"),
	new Car("ZAZ")

};


Car c = List[1];

...

for (int i = 0; i < my_garage.Length; i++)
	Debug.Log("Car name: " + List[i].Name);

...

foreach (Car c in my_garage)
	Debug.Log("Car name: " + c.Name);

...

Car[] car_array = my_garage.ToArray();

~~~


<br/>

### Dictionary

~~~

Dictionary<string, Car> my_garage = new Dictionary<string, Car>();

Dictionary.Add( "fathers car", new Car("Golf"));
Dictionary.Add( "mothers car", new Car("Corolla"));

...

Car c = my_garage["mothers car"];
Debug.Log( c.Name );


~~~


<br/>

### Создание специальных обобщенных методов

Представим себе задачу, когда нам теперь нужно создать некий универсальный метод, который меняет местами два входящих параметра.

Для начала давайте сделаем простой вариант для типа Car.

~~~

void SwapCar(ref Car c1, ref Car c2) {
	
	Car _temp;
	_temp = c1;
	c1 = c2;
	c2 = c1;
	
}

~~~

А теперь создадим обобщенный метод:


~~~

void SwapUniversal<T>(ref T c1, ref T c2) {
	
	T _temp;
	_temp = c1;
	c1 = c2;
	c2 = c1;
	
}

...

int a = 12;
int b = 20;

SwapUniversal<int>( a, b );

...

Car fCar = new Car("Golf");
Car mCar = new Car("Corolla");

SwapUniversal<Car>( fCar, mCar );

Debug.Log( fCar.Name );				// Toyota

~~~

<br/>

Также нужно сказать о том, что обобщенные методы могут вызываться без явного указания типа, если имеют входные параметры типа.

~~~

Car fCar = new Car("Golf");
Car mCar = new Car("Corolla");

SwapUniversal( fCar, mCar );

Debug.Log( fCar.Name );				// Toyota

~~~

Однако это делает код более запутанным и делать этого не рекомендуется.



<br/>

### Выведение параметров типа

Делается это при помощи оператора **typeof**

~~~

void DisplayBaseClass<T>() {
	Debug.Log( string.Format( "Base class of {0} is {1}", typeof(T), typeof(T).BaseType ) );
}

~~~



<br/>


### Создание специальных обобщенных структур и классов


~~~

Point<int> pint = new Point<int>(10, 10);
Point<double> p2 = new Point<double>(5.4, 3.8);


public struct Point<T> {
	private T pos_x;
	private T pos_y;
	
	public Point(T x, T y) {
		pos_x = x;
		pos_y = y;
	}
	
	public T X {
		get { return pos_x; } 
		set { pos_x = value; }
	}
	
	public T Y {
		get { return pos_y;  }
		set { pos_y = value; }
	}
}

~~~

<br/>

### Ключевое слово default

Позволяет установить значение по-умолчанию для обобщений.

Напомнить, что:

1. Стандартное значение числовых велечин = 0
2. Ссылочные типы имеют стандартное значение null
3. Поля структур устанавливаются в 0 (для типов знчений) и в null (для ссылочных типов)

<br/>
Пример:

~~~

public struct Point<T> {

	ResetPoint() {
		X = default(T);
		Y = default(T);
	}

}

~~~ 

<br/>

### Ограничение параметров типа. Ключевое слово where.

Параметр типа можно ограничить (с использованием ключевого слова where)

Варианты ограничений:

* where T : struct - тип должен быть структурой
* where T : class - тип должен быть классом
* where T : new() - тип должен иметь стандртный конструктор
* where T : BaseClassName - тип должен быть наследником указанного класса
* where T : InterfaceName - тип должен реализовывать интерфейс

<br/>

Пример:

~~~

// одно ограничение

public class MyGenericClass<T> where T : new() 
{
	...
}


//несколько ограничений

public class MyGenericClass<T> where T :  class, ICar, new() 
{
	...
}

~~~








