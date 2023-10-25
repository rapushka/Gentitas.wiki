> I love initialization syntax too much

For the components:
```csharp
[Game] public sealed class HealthComponent : IComponent { public int Value; }

[Game] public sealed class PlayerComponent : IComponent { }
```
> i.e for all components

Will be generated code:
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

# Usage
## Initialization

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

## Fields edit
```c#
foreach (var entityWrapper in entites.Wrap())
{
	entityWrapper.Health -= 10;
}
```
- [ ] 🔴 TODO: check if properties allow  `-=` syntax

instead of:
```c#
foreach (var entity in entites)
{
	entity.ReplaceHealth(entity.health.Value - 10);
}
```
