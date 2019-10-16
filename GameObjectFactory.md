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