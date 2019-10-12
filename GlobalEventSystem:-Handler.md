# Обработчики событий
Событие одно - обработчиков события может быть много. Обработчики должны содержать логику обработки события соответствующего типа. Каждый обработчик должен наследовать и реализовывать интерфейс `IEventHandler<TEvent>`
## Создание обработчика события
### Реализация интерфейса `IEventHandler<TEvent>`
Самый прямой способ создать обработчик события это реализовать интерфейс `IEventHandler<TEvent>` в пользовательском типе. Например так:
```csharp
class SomeEventHandler : IEventHandler<SomeEvent>
{
   void Execute(SomeEvent arg)
       => printf($"Hello from handler. Arg: {arg}");
}
```
`SomeEventHandler` является обработчиком события SomeEvent.
Теперь чтобы этот обработчик смог получать уведомления о событиях, необходимо сделать экземпляр этого обработчика, а после подписать этот экземпляр на уведомления с помощью класса `EventAggreagator`. Сделаем это внутри компонента:
```csharp
class SomeMonoBehaviour : MonoBehaviour
{
    private IEventHandler<SomeEvent> _currentHandler;
    
    private void Awake()
        => _currentHandler = new SomeEventHandler();

    private void OnEnable()
        => EventAggregator.AddHandler(_currentHandler);
    private void OnDisable()
        => EventAggregator.RemoveHandler(_currentHandler);
} 
```
В примере выше мы создаем экземпляр обработчика в методе `Awake`, после чего в методе `OnEnable` мы подписываем обработчика на уведомления о событиях. `OnDisable` содержит отписку от уведомлений о событии

 

