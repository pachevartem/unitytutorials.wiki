Courutine!
===================
> Корутины (**Coroutines**, *сопрограммы*) в ***Unity3D*** — простой и удобный способ запускать функции, которые должны работать параллельно в течение некоторого времени.


### **План занятия**

* Создать проект 
* Создать объект из-под кода (куб) 

> ```
> void CreateCube()
> {
> 		GameObject.CreatePrimitive(PrimitiveType.Cube);
> }

* Создать 10 объектов используя for

>```sequence
>  private void Start()
>  {
>        for (int i = 0; i < 10; i++)
>        {
>            CreateCube();
>        }
>  }
>```

* **Поставить задачу** визуализировать появление кубов через заданный промежуток времени 
Написать первую корутину используя ***yield return new WaitForSecond***

>```sequence
>private void Start()
>    {
>        StartCoroutine(CreateCubesInRangeTime());
>    }
>
>IEnumerator CreateCubesInRangeTime()
>    {
>        for (int i = 0; i < 10; i++)
>        {
>            CreateCube();
>            yield return new WaitForSeconds(SpawnTime);
>        }  
>    }
>```

 *  Показать альтернативный вариант используя метод ***InvokeRepeating***
 
>```sequence
>private void Start()
>    {
>     InvokeRepeating("CreateCube",0,SpawnTime);
>    }
>
>void CreateCube()
>    {
>        GameObject.CreatePrimitive(PrimitiveType.Cube);
>    }
>```
 * Рассказать о разнице ***InvokeRepeating()*** и Courutine
 * **Поставить задачу** перемещение объекта из точки А в точку Б используя **yield return null**

 * Добавить, вращения за объектом ***Quaternion.Lerp*** 

>```sequence
>Player.transform.rotation = Quaternion.Lerp(Player.transform.rotation,Quaternion.LookRotation(->Player.transform.position+target.position), Time.deltaTime);
>```

