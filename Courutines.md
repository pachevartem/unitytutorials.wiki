Unity3D. Коротко о Courutine!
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
> 	public float speedMove = 10;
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



 * **Поставить задачу** перемещение объекта из точки А в точку Б используя **yield return null**

 * Добавить, вращения за объектом ***Quaternion.Lerp*** 

>```sequence
> Player.transform.rotation = Quaternion.Lerp(Player.transform.rotation,Quaternion.LookRotation(-Player.transform.position+target.position), Time.deltaTime);
>```

* Пактическое задание. Сделать таймер. 

