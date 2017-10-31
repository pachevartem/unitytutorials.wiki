Unity3D. Коротко о Coroutine!
===================
>__________________

>В сети очень много информации которая связана с работой Корутин в Unity3D.

> [Хабрахабр. Работа с Корутинами в Unity](https://habrahabr.ru/post/216185/) - отличная статья по основам работы с корутинами
> 	
> [Википедия](https://ru.wikipedia.org/wiki/%D0%A1%D0%BE%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B0) - набор информации про сопрограммы
> 	
> [Unity - Руководство: Coroutines](https://docs.unity3d.com/ru/530/Manual/Coroutines.html) - пару примеров и информация по использованию. 
> 	
> [Unity3D. Video tutorials](https://unity3d.com/ru/learn/tutorials/topics/scripting/coroutines) - Обучающие материалы - скриптинг - корутины. Примеры использования. 
>___________

###Цель статьи - примеры работы и не более, а так же фидбек от сообщества.


## Задача 1. Используя С# создать объект на сцене. 
* Создать проект
* Сохранить сцену
* Создать скрипт. GameController.cs
* В сцене создтайте пустой объект. Hierarchy-Create-CreateEmpty. Переименуйте появившийся GameObject в  GameController. 
* Выделите GameObject и в окне Inspector нажмите AddComponnet - Script - GameController (или перетяните мышкой скрипт, который вы создали на объект)
* Откройте скрипт и добавте метод CreateCube и вызовите его в методе Start():

> ~~~
>	void Start ()
>	{
>		CreateCube();
>	}
>	
>	GameObject CreateCube()
>	{
>		return GameObject.CreatePrimitive(PrimitiveType.Cube);
>	}
> ~~~

* Запустите приложение и вы увидите как у Вас создался объект в сцене

## Задача 2. Cоздать 5 объектов на сцене c равными расстояниями между ними.  
* Модифицируем метод Start() в скрипте GameController.cs. Создаем переменную Range,  в которую запишем расстояние между нашими объектами. 

> ~~~
>	public float range = 1.2f; // расстояние между объектами
>	void Start ()
>	{
>		for (int i = 0; i < 5; i++)
>		{
>			var _obj = CreateCube();
>			_obj.name = i+" cube";
>			_obj.transform.position= new Vector3(i*range, 0, 0);
>		}
>	}
>~~~

Сохраните скрипт и запустите Unity. Вы увидите как у Вас создался ряд из 5 кубиков. В окне Hierarhy вы сможете увидеть как проименованы Ваши объекты. 
## Задача 3. Создать кубики с интервалом времени.
Эту задачу можно будет решить несколькими способами. Все рассмотренные способы могут использоваться Вами. 
### Способ 1. Update + Delay.
Модифицируем класс GameController.cs. Добавив необходимые переменные. 
Публичные перменные (public)
>~~~
> delay =1 - отображается в панели Inspector, отвечает за время задежки.
> CountObj = 5 - отвечает за количество элементов
> ~~~

Приватные перменные (private), будут использоваться в методе Update() и постоянно перезаписываться.

>~~~
>_currentDelay =0
>_currentObject =0;
> ~~~

Листинг: 
>~~~
>	public float delay = 1f;
>	public float CountObj = 5;
>	public float range = 1.2f; // расстояние между объектами
>	
>	private float _currentDelay = 0;
>	private float _currentObject = 0;
>	
>	void Start ()
>	{
>	
>	}
>	
>	GameObject CreateCube()
>	{
>		return GameObject.CreatePrimitive(PrimitiveType.Cube);
>	}
>
>	void Update()
>	{
>		_currentDelay += Time.deltaTime;
>		if (_currentDelay>delay && _currentObject<CountObj)
>		{
>			_currentDelay = 0;
>			var _obj = CreateCube();
>			_obj.name = _currentObject + " cube";
>			_obj.transform.position =  new Vector3(_currentObject*range,0,0);
>			_currentObject++;
>		}
>	}
>~~~

Временные переменные ***_current****** переписываются и проверяются каждый кадр. Тем самым мы проверяем условие, если прошло больше времени чем установленное время задержки и количество объектов не превышает допустимое, то создать объект на сцене. 

Минусы - переменная _currentDelay всегда больше delay, теряем точность. Для задачь не требующих точного времени исполнения, такая техника может подойти. 

### Способ 2. InvokeRepeating; 
Модифицируем класс GameController.cs. Добавив необходимые переменные и методы. 

Листинг: 
> ~~~
> void Start ()
>	{
>		InvokeRepeating("SetCubePosition",0,delay);
>	}
>
> private void SetCubePosition()
>	{
>		var _obj = CreateCube();
>		_obj.name = _currentObject + " cube";
>		_obj.transform.position = new Vector3(_currentObject*range,0,0);
>		_currentObject++;
>
>		if (_currentObject>= CountObj)
>		{
>			CancelInvoke();	
>		}
>	}
> ~~~


**InvokeRepeating** - выполняет метод с заданой задеркой (первый параметр - 0 сек), с переодичностью (второй параметры, в нашем случае delay). После того как счетчик объектов _currentObject дойдет до придела вызываем **CancleInvoke** - отменить все *InvokeRepeating* вызванных на данном экземпляре.  

>>[CancleInvoke. Unity3d.com](https://docs.unity3d.com/ScriptReference/MonoBehaviour.CancelInvoke.html)
>>
>>[InvokeRepeating. Unity3D.com](https://docs.unity3d.com/ScriptReference/MonoBehaviour.InvokeRepeating.html)

### Способ 3. Courutine;
*Думал дойдем быстрее, но я решил выше описать знакомые мне приемы, которые позволяют мне не пользоваться корутинами в ряде случаев.*

Корутины (**Coroutines**, *сопрограммы*) в ***Unity3D*** — простой и удобный способ запускать функции, которые должны работать параллельно в течение некоторого времени.

Unity3D выполняет ***код в одном потоке***. Не будем вдаваться в подробности, обещал больше практики.

Что нового:

***IEnumerator nameCourutine()*** - создает ***"псевдопоток"***, которые вполняется одельно от Update(). 

***yield return new WaitForSeconds()*** - приостанавливает работу ***псевдопотока*** на заданное время в секундах. 

Модифицируем класс GameController.cs. Добавив необходимые переменные и методы. 

>~~~
>  public float delay = 1f;
>	public float CountObj = 5;
>	public float range = 1.2f; // расстояние между объектами
>	void Start ()
>	{
>		StartCoroutine(MakeCube());
>	}
>
>	IEnumerator MakeCube()
>	{
>		for (int i = 0; i < CountObj; i++)
>		{
>			var _obj = CreateCube();
>			_obj.name = i+" cube";
>			_obj.transform.position= new Vector3(i*range, 0, 0);
>			yield return new WaitForSeconds(delay);
>		}
>	}
>
>	GameObject CreateCube()
>	{
>		return GameObject.CreatePrimitive(PrimitiveType.Cube);
>	}
>~~~

Стоит заметить, что исчезли переменные ***_count******. 


## Задача 4. Переместим объект из точки А в точку Б. Плавно...  

Продолжим работать в данном скрипте GameController.cs он оам еще понадобится. Для удобства работу, просто удалюм строку в которой в методе Start() запускается наша корутина, чтобы кубики не создавались. 

Теперь необходимо создать 2 объекта и одну Корутину. Объект который будем перемещать и место, куда мы будем перемещать объект. 

>~~~
> 	public Transform Player; - ссылка на объект персонажа
> 	public Transform targetZone; - ссылка объект к которому необходимо двигаться
> 	public float speedMove = 10; - скорость перемещения 
>~~~

Учитывая написанный код, в вашем скрипте GameController.cs должны быть такие строки.
>~~~
> 	public Transform Player;
> 	public Transform targetZone;
> 	public float speedMove = 1;
> 	
> 	void Start ()
> 	{
> 		StartCoroutine(MoveToTarget());
> 	}
> 	IEnumerator MoveToTarget()
> 	{
> 		while (true)
> 		{
> 			Player.position = Vector3.Lerp(Player.position, targetZone.position, Time.deltaTime*speedMove);
> 			yield return null;
> 		}
> 	}
> ~~~

В сцене создайте 2 объекта кубик и пустушку. Кубик поместите в ячейку **Player**, а пустушку в ячейку **targetZone** в окне Inspector. Регулируйте параметр speedMove, чтобы объект достигал цели быстрее. 

## Задача 5. Поворот объекта плавно. Сделаем так, чтобы объект следил за точкой. 
В методе *Start()* выключим работу корутины *MoveToTarget()* и напишем новую корутину отвечающую за ***плавный повоторот*** объекта. 

Будем использывать ***[Quaternion.Lerp](https://docs.unity3d.com/ScriptReference/Quaternion.Lerp.html)***

>~~~
> 	public float speedRotate = 10;
> 	
> 	void Start ()
> 	{
> 		StartCoroutine(RotatePlayer());
> 	}
> 	
> 	IEnumerator RotatePlayer()
> 	{
> 		while (true)
> 		{
> 			Player.rotation = Quaternion.Lerp(Player.rotation,
> 				Quaternion.LookRotation(targetZone.position-Player.position),
> 				Time.deltaTime*speedRotate);
> 			yield return null;
> 		}
> 	}										
>~~~

Тут каждый кадр интерполируется значение от текущего кватерниона player до необходимого с шагом Time.deltaTime (время на отрисовку кадра) * speedRotate(скорость поворота). 

Запустив Unity вы увидите как кубик стоит на месте и смотрит всегда в направлении пустышки. Где можно использовать данный прием: 

* Поворот камеры за объектом
* Поворот орудия башни в TD (Tower Defense)
* Все что связано с плавным поворотом))))  

## Задача 6. Сделать 2 зависимые корутины друг от друга. Перемещение и вращение объекта отдельно. 
Давайте представим, что у вас есть Охранник, который патрулирует территорию. Вам необходимо заставить ходить охранника по периметру. в нашем случает роль охранника будет выполнять кубик Player. 
Напишем следующий код в Gamecontroller.cs.
 
Листинг:

>~~~
> 	public int StepGuard = 5; // колличество шагов охранника
> 	
> 	void Start ()
> 	{
> 		StartCoroutine(GuardStep());
> 	}
> 
> 	IEnumerator GuardStep()
> 	{
> 		for (int i = 0; i < StepGuard; i++)
> 		{
> 			Player.transform.Translate(Vector3.forward);
> 			yield return new WaitForSeconds(.5f);
> 		}
> 		yield return GuardRotate();
> 	}
> 
> 	IEnumerator GuardRotate()
> 	{
> 		for (int i = 0; i < 90; i++)
> 		{
> 			Player.transform.Rotate(Vector3.up);
> 			yield return  new WaitForSeconds(.02f);
> 		}
> 		yield return GuardStep();
> 	}
> ~~~
 
[Коротко о yield](https://habrahabr.ru/post/216185/). Cуществует несколько вариантов для возвращаемых в yield значений:

> >Продолжить после следующего FixedUpdate:
> >***yield return new WaitForFixedUpdate();***
_____________
> >Продолжить после следующего LateUpdate и рендеринга сцены:
> >***yield return new WaitForEndOfFrame();***
_____________
> >Продолжить через некоторое время:
> >***yield return new WaitForSeconds(0.1f);*** // продолжить примерно через 100ms
_____________
> >Продолжить по завершению другого корутина:
> >***yield return StartCoroutine(AnotherCoroutine());***
_____________
> >Продолжить после загрузки удаленного ресурса:
> >***yield return new WWW(someLink);***
_____________
>>Все прочие возвращаемые значения указывают, что нужно продолжить после прохода текущей итерации цикла Update:
>>***yield return null;***
>>_____________
>>Выйти из корутины можно так: ***yield return break;***

Итак мы видим, что запустив один сопроцесс, по оконачанию его мы запускаем следующий сопроцесс, а тот в свою очередь запускает другой. 

## Задача 7. Загрузить аватарку из соцеальный сети в Unity3D. 
Наша задача подгрузить изображение в unity3D. для примера создадим Plane. Hierarchy-Create-3D Object- Plane. После чего необходимо создать материал для нашего plane. Перейдите в окно Project и создайте материал. Теперь Давайте модифицируем наш код.

Листинг: 
> ~~~
> 	public Texture texture;
> 	public Material planeMat;
> 	
> 	void Start ()
> 	{
> 		StartCoroutine(loadPic());
> 	}
> 
> 	IEnumerator loadPic()
> 	{
> 		WWW myPicture = new WWW("https://www.blogcdn.com/www.engadget.com/media/2012/11/unity-logo.jpg");
> 		yield return myPicture;
> 		texture = myPicture.texture;
> 		planeMat.mainTexture = texture;
> 
> 	}
> ~~~

Напоминаю - ***Необходимо подключение к интернету***. В целом, в можете грузить любые данные с помощью класса [WWW](https://docs.unity3d.com/ScriptReference/WWW.html), а корутина позволит вам ожидать загрузки, не тормозя главный поток. 

## Задача 8. Таймер. Часы. Счетчики и всякое такое.
Необходимо считать сколько времени нажата клавиша пробел.

Листинг: 
> ~~~
> 	public float secTime=0;
> 
> 	void Update()
> 	{
> 		if (Input.GetKey(KeyCode.Space))
> 		{
> 			StartCoroutine(MyTimer());
> 		}
> 		else
> 		{
> 			secTime = 0;
> 		}
> 		
> 	}
> 
> 	IEnumerator MyTimer()
> 	{
> 			Debug.Log(secTime);
> 			secTime += Time.deltaTime;
> 			yield return null;
> 		
> 	}
>~~~

Каждый кадр в методе ***update*** проверяется нажата ли клавиша Space. Если да запускаем сопрцесс, который считает, сколько времени нажата клавиша. Когда клавиша отпущена таймер онулируется.

__________________
__________________
__________________
Вот и весь накопленный опыт по испозьзованию корутин. Критикуйте, предлагайте примеры - дополню статью интересными вещами. 
__________________
__________________
__________________

Весь листинг:
>~~~ 
> using System.Collections;
> using System.Collections.Generic;
> using UnityEngine;
> 
> public class GameController : MonoBehaviour
> {
> 	public Transform Player;
> 	public Transform targetZone;
> 	public float speedMove = 1;
> 	public float speedRotate = 10;
> 	
> 	public float delay = 1f;
> 	public float CountObj = 5;
> 	public float range = 1.2f; // расстояние между объектами
> 
> 	public int StepGuard = 5; // колличество шагов охранника
> 
> 	public Texture texture;
> 	public Material planeMat;
> 
> 	public float secTime=0;
> 
> 	void Update()
> 	{
> 		if (Input.GetKey(KeyCode.Space))
> 		{
> 			StartCoroutine(MyTimer());
> 		}
> 		else
> 		{
> 			secTime = 0;
> 		}
> 		
> 	}
> 
> 	IEnumerator MyTimer()
> 	{
> 			Debug.Log(secTime);
> 			secTime += Time.deltaTime;
> 			yield return null;
> 		
> 	}
> 
> 	IEnumerator loadPic()
> 	{
> 		WWW myPicture = new WWW("https://www.blogcdn.com/www.engadget.com/media/2012/11/unity-logo.jpg");
> 		yield return myPicture;
> 		texture = myPicture.texture;
> 		planeMat.mainTexture = texture;
> 
> 	}
> 	IEnumerator GuardStep()
> 	{
> 		for (int i = 0; i < StepGuard; i++)
> 		{
> 			Player.transform.Translate(Vector3.forward);
> 			yield return new WaitForSeconds(.5f);
> 		}
> 		yield return GuardRotate();
> 	}
> 	IEnumerator GuardRotate()
> 	{
> 		for (int i = 0; i < 90; i++)
> 		{
> 			Player.transform.Rotate(Vector3.up);
> 			yield return  new WaitForSeconds(.02f);
> 		}
> 		yield return GuardStep();
> 	}
> 	IEnumerator RotatePlayer()
> 	{
> 		while (true)
> 		{
> 			Player.rotation = Quaternion.Lerp(Player.rotation,
> 				Quaternion.LookRotation(targetZone.position-Player.position),
> 				Time.deltaTime*speedRotate);
> 			yield return null;
> 		}
> 	}
> 	IEnumerator MakeCube()
> 	{
> 		for (int i = 0; i < CountObj; i++)
> 		{
> 			var _obj = CreateCube();
> 			_obj.name = i+" cube";
> 			_obj.transform.position= new Vector3(i*range, 0, 0);
> 			yield return new WaitForSeconds(delay);
> 		}
> 	}
> 	GameObject CreateCube()
> 	{
> 		return GameObject.CreatePrimitive(PrimitiveType.Cube);
> 	}
> 	IEnumerator MoveToTarget()
> 	{
> 		while (true)
> 		{
> 			Player.position = Vector3.Lerp(Player.position, targetZone.position, Time.deltaTime*speedMove);
> 			yield return null;
> 		}
> 	}
> }
> ~~~


