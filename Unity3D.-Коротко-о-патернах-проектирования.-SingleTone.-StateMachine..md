# Unity3D. Коротко о патернах проектирования. SingleTone. StateMachine.

## Задача. Сделать машину состояний. 1 состояние - вращение. 2 состояние - покой.


#### 1.Singleton
> **Немного информации из сети (ознакомтесь).**
> 
>[wiki.unity3d.com](http://wiki.unity3d.com/index.php/Singleton)
>
>[Хабр](https://habrahabr.ru/post/212055/)
>
<br>

#### 2.StateMachine
> **Посмотрим на материалы из сети**
> 
> [Простой конечный автомат на Unity](https://habrahabr.ru/post/206120/)
> 
> [Еще одна простая стейт машина для Unity](https://habrahabr.ru/post/242977/)
> 
> [Классный Ассет. Советую обратить внимание](https://www.assetstore.unity3d.com/en/#!/content/19323)
> 

* Создайте проект Unity3D
* Сохраните сцену 

Для начала необходимо создать абстрактный класс, в котором мы опишем сам тип состояния. В нашем случае необходимо определение метода **Update()**

Создайте папку Script/StateMachine и создате первый скрипт.

> ~~~
> using StateMachine;
> 
> public abstract class AbstartcState
> {
>     public abstract void Update();
>     public abstract void Handle(_myStateMachine machine);
> }
> ~~~

Данный абстрактный класс позволит переопределить метод **Update()**. а метод **Handle()** в свою очередь позволит переходить от одного состояния к другому.

Теперь необходимо создать 2 новых состояние для нашей системы. 
>**Листинг** StateOne.cs
>__________________
> ~~~
> using UnityEngine;
> 
>     public class StateOne: AbstartcState
>     {
>         public override void Update()
>         {
>            UnityEngine.Debug.Log("StateOne");
>         }
> 
>         public override void Handle(_myStateMachine machine)
>         {
>             machine.State = new StateTwo();
>         }
>     }
> ~~~

<br>

>**Листинг** StateTwo.cs
>__________________
>
> ~~~
>     public class StateTwo: AbstartcState
>     {
>         public override void Update()
>         {
>             UnityEngine.Debug.Log("state Two");
>         }
> 
>         public override void Handle(_myStateMachine machine)
>         {
>             machine.State = new StateOne();
>         }
>     }
> ~~~

Теперь наглядно видно, что в методе Handle() мы осуществляем переход от одного сотояние в другое. Теперь появилась возможность создать саму машину состояний. Создаем _myStateMachine.cs

>**Листинг** _myStateMachine.cs
>__________________
> ~~~
> public class _myStateMachine
>     {
>         public AbstartcState State { get; set; }
> 
>         public _myStateMachine(AbstartcState state)
>         {
>             State = state;
>         }
> 
>         public void Requset()
>         {
>             this.State.Handle(this);
>         }
>     }
> ~~~

Теперь система готово к использованию. Стоит заметить, что ни один класс не унаследован от MonoBehavior

Создадим GameController.cs - поместим их в сцену.
>**Листинг** _myStateMachine.cs
>__________________
> ~~~
> public class GameController : MonoBehaviour
> {
>     private _myStateMachine _machine = new _myStateMachine(new StateOne());
>     public static GameController Instanse;
>  
>     public GameObject Player;
>       
>     void Singleton()
>     {
>         if (Instanse != null && Instanse != this)
>         {
>             Destroy(gameObject);
>             return;
>         }
>          
>         Instanse = this;
>         DontDestroyOnLoad(gameObject);
>     }
> 
>     private void Awake()
>     {
>         Singleton();
>     }
> 
>     private void Update()
>     {
>         _machine.State.Update();
>         if (Input.GetMouseButtonDown(0))
>         {
>             _machine.Requset();
>         }
>     }  
> }
> ~~~

Как это работает? По нажатию левой кнопки мыши в консоле меняется вывод сообщений. 

Добавте в сцену кубик. Перенесите его в GameController.cs

Перейдите в одно из состояний и добавте там метод Rotate();
> ~~~
> using UnityEngine;
> 
> namespace StateMachine
> {
>     public class StateOne: AbstartcState
>     {
>         public override void Update()
>         {
>            UnityEngine.Debug.Log("StateOne");
>             _Rotate();
>         }
> 
>        
> 
>         public override void Handle(_myStateMachine machine)
>         {
>             machine.State = new StateTwo();
>         }
>         
>         void _Rotate()
>         {
>             GameController.Instanse.Player.transform.Rotate(Vector3.up);
>         }
>     }
> }
> ~~~

Теперь одно из состояний будет вращать Ваш кубик. 

