I love initialization syntax too much

in:
```csharp
[Game] public sealed class HealthComponent : IComponent { public int Value; }

[Game] public sealed class PlayerComponent : IComponent { }
```

out:
```csharp
public class GameEntityWrapper
{
	public GameEntityWrapper() : this(Contexts.sharedInstance.game.CreateEntity()) { }

	public GameEntityWrapper(GameEntity entity) => Entity = entity;

	public GameEntity Entity { get; }

	public int Health { get => Entity.health.Value; set => Entity.ReplaceHealth(value); }
	public bool IsPlayer { get => Entity.isPlayer; set => Entity.isPlayer = value; }
}
```

and:
```csharp
public partial class GameEntity
{
	public GameEntityWrapper Wrap() => new(this);
}
```

and maybe:
```C#
public static class WrapExtension
{
	public static IEnumerable<GameEntityWrapper> Wrap(this IEnumerable<GameEntity> @this)
		=> @this.Select((e) => e.Wrap());
}
```

usage:
```csharp
var playerEntity = new GameEntityWrapper
{
	Health = 100,
	IsPlayer = true,
};
```
instead of:
```csharp
var playerEntity = Contexts.sharedInstance.game.CreateEntity();
playerEntity.AddHealth(100);
playerEntity.isPlayer = true;
```

also usage
```c#
foreach (var entityWrapper in entites.Select.Wrap())
{
	entityWrapper.Health -= 10;
}
```