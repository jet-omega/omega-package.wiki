# Фабрика GameObject`ов
Фабрика нужна для облегчения создания новых GameObject`ов. 
GameObjectFactory представляет собой три класса: 
- `GameObjectFactory` - класс, который является базовым для всех разновидностей фабрик. А также является начальной точкой для создания фабрик
- `GameObjectFactoryNew` - фабрика новых GameObject`ов
- `GameObjectFactoryPrefab` - фабрика новых GameObject`ов основанных на префабе

## Создание новой фабрики
Все фабрики начинаются с класса `GameObjectFactory`.
Например, создадим простую фабрику новых объектов, которая устанавливает всем новым объектам имя (поле `name`) - "Created by Factory"
```csharp
var factory = GameObjectFactory.New().SetName("Created by Factory");
``` 

Теперь, мы можем производить объекты с помощью `factory`:
```csharp
// Создание фабрики
var factory = GameObjectFactory.New().SetName("Created by Factory");

// Создастся объект с именем "Created by Factory"
var oneInstance = factory.Build(); 

// Создастся 10 объектов с именем "Created by Factory"
var tenInstance = factory.Build(10); 

// Создастся объект с именем "Created by Factory" и из этого объекта будет получен компонент `Transform`
var oneInstanceToTransfrom = factory.Build<Transfron>();

// Создастся 10 объектов с именем "Created by Factory" и из каждого объекта будет получен компонент `Transfrom`
var tenInstanceToTransfrom = factory.Build<Transfron>(10); 
``` 

## Возможности фабрик
Любая фабрика основана на специальном конвейере для GameObject`ов (`GameObjectPipeline`), конвейер это просто множество элементов конвейера (`IPipelineElement`), которые имеют только один метод: `void Execute(GameObject gameObject)`, реализация которого задает поведение этого элемента.
Всего элементов конвейера 7:
- SetTag - Устанавливает тэг для всех новых объектов
- SetName - Устанавливает имя для всех новых объектов
- SetLayer - Устанавливает слой для всех новых объектов
- SetParent - Устанавливает родителя для всех новых объектов
- AddComponent<T> - Добавляет компонент на все новых объекты
- MissingComponent<T> - Требует наличия компонента на всех новых объектах, иначе добавляет их сам
##### В разработке
- CustomElement - Пользовательская часть конвейера (задается функцией)
- Positon
- Rotation
- Scale

## Примеры использования
### Быстрое и удобное конфигурирование объекта
```csharp
GameObject container = GameObjectFactory.New()
    .SetParent(root).
    .SetName("Container")
    .SetTag(Tags.Container)
    .AddComponent<Grid>()
    .AddComponent<ContainerController>()
    .Custom(go=>ContainerDispatcher.Add(go));
    .Build()
```

### Быстрое и удобное конфигурирование множества объектов
```csharp
Particle particles = GameObjectFactory.New()
    .SetParent(particlesContainer).
    .SetLayer("Effects")
    .AddComponent<Particle>()
    .AddComponent<TransferScript>()
    .Build<Particle>(10, (consignment,p) => p.SetNumber(consignment.Count))
```