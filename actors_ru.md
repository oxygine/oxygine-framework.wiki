# Граф сцены
Низкоуровневые 2D-фрейморки предоставляют функционал, в котором вам необходимо вручную рисовать изображения для каждого кадра.
 
Oxygine - это не низкоуровневый 2D-фрейморк поэтому в дополнение к этому он предоставляет свой граф сцены.

## Пример
Вы можете создать спрайт(Sprite), установить его положение и картинку, прицепить к объекту отображения (называется Сцена/Stage) и "забыть" о нём. Спрайт будет отображаться и обновляться автоматически в каждом кадре. Вы можете сказать спрайту: "повернись на 360 градусов 5 раз за 2 секунды а затем убери себя".

```cpp
spSprite sprite = new ColorRectSprite;
sprite->setPosition(300, 300);
sprite->setSize(100, 100);
sprite->attachTo(getStage()); 
sprite->addTween(Sprite::TweenRotation(2*PI), 2000, 5)->detachWhenDone();
```

Вы можете создать второй *"дочерний"* спрайт, который будет прицеплен (attach) к существующему и они будут вращаться оба:

```cpp
spSprite child = new ColorRectSprite;
child->setSize(30, 30);
child->attachTo(sprite);
```

Исли вы хотите обработать щелчок мыши или касание на *"дочернем"*, подпишитесь на событие щелчка:

```cpp
void onSpriteClicked(Event*)
{
	printf("clicked to child");
}

EventCallback callback = onSpriteClicked;
child->addEventListener(TouchEvent::CLICK, callback );
```

Если больше не хотите обрабатывать событие щелчка на этом спрайте - удалите обработчик (listener):

```cpp
child->removeEventListener(TouchEvent::CLICK, callback);
```
> it works only if you create callback with *CLOSURE* - CLOSURE(someptr, classmethod)

Если вам больше не нужен дочерний объект, просто отцепите (detach) его:

```cpp
child->detach();
```

Вам не нужно вызвать **delete**, потому что спрайты (и другие подклассы Actor) управляются "умными" указателями (smart pointers). Они хранят в себе счётчик ссылок. Спрайт будет автоматически удалён как только вы уберёте последнюю ссылку на него. 

Классы Oxygine с префиксом **sp** - это "умные" указатели. Например **spSprite** это просто такой typedef:

```cpp
typedef ox::intrusive_ptr<ox::Sprite> spSprite;
```

#Актёры
 
![Actor inheritance](img/actor.png)
 
 

## Actor
[Actor](http://oxygine.org/doc/api/classoxygine_1_1_actor.html) это базовый класс в графе сцены. 
Его можно перемещать, вращать, масштабировать, анимировать. Актёры могут иметь дочерние объекты актёров. Когда родительский объект меняется, все дочерние объекты меняются вместе с ним.

у класса Actor есть свойства:

- трансформация (transformation) ( например, положение, масштаб, вращение)
- якорная точка (anchor point)
- размер (size)
- имя (name)
- прозрачность (transparency)
- список дочерних объектов (list of children)
- список добавленных твинов (list of added tweens)
- и т.д. 




## Sprite (Спрайт)

Вы будете часто использовать спрайты [Sprites](http://oxygine.org/doc/api/classoxygine_1_1_sprite.html) в своей программе.
Sprite это подкласс Actor. он используется для изображения картинок и анимации.


![](img/sprite.png)

## Polygon (Полигон)
[Polygon](http://oxygine.org/doc/api/classoxygine_1_1_polygon.html) это подкласс Sprite. Используется для отображения произвольного массива вершин.  

![](img/polygon.png)

## TextField (Текстовое поле)
[TextField](http://oxygine.org/doc/api/classoxygine_1_1_text_field.html) это подкласс Actor. Используется для отображения текста.

![](img/text.png)

## Progress Bar (Полоса прогресса)
[ProgressBar](http://oxygine.org/doc/api/classoxygine_1_1_progress_bar.html) это подкласс Sprite. Используется для отображения прогресса.

![](img/progressbar.png)

## ColorRectSprite (Цветной прямоугольник)
[ColorRectSprite](http://oxygine.org/doc/api/classoxygine_1_1_color_rect_sprite.html) это подкласс Sprite. Это просто прямоугольник залитый одним цветом.

![](img/colorrect.png)

## ClipRectActor (Прямоугольная обрезка)
[ClipRectActor](http://oxygine.org/doc/api/classoxygine_1_1_clip_rect_actor.html) это подкласс Actor. Используется для обрезки (clip) изображения дочерних объектов вне своих границ.

## Box9Sprite (Коробка-9)
[Box9Sprite](http://oxygine.org/doc/api/classoxygine_1_1_box9_sprite.html) это подкласс Sprite. Используется для масштабирования изображения таким образом что 4 угла остаются нетронутыми, 4 грани растягиваются/сжимаются по одной оси, а центр - по обеим. графически он выглядит приблизительно так:

![](img/box9sprite.jpg)


## MaskedSprite (МаскИрующий спрайт)
[MaskedSprite](http://oxygine.org/doc/api/classoxygine_1_1_masked_sprite.html) это подкласс Sprite. Используется для маскИрования своих дочерних объектов.

![](img/mask.png)