**Generates** – `MonoBehaviour` for component marked with the `[Behaviour]` attribute
<br>
Final result will looks like this:
<br>
![image](https://github.com/rapushka/Gentitas/assets/73071447/2a8aaee2-147b-418e-91c8-532d3d8cb78d)

<br>

A very basic generator. Even the [base tutorial](https://github.com/sschmid/Entitas/wiki/Custom-Code-Generator-Tutorial) deals with a similar generator
<br>
<br>

# Example: 
for the components:

```csharp
[Game] [Behaviour] public sealed class HealthComponent : IComponent { public int Value; }

[Game] [Behaviour] public sealed class PlayerComponent : IComponent { }
```

<br>
will be generated code:

```csharp
[RequireComponent(typeof(GameEntityBehaviour))]
public class HealthComponentBehaviour : GameComponentBehaviourBase
{
	[SerializeField] private int _value;

	public override void AddToEntity(ref GameEntity entity)
	{
		entity.AddHealth(_value);
	}

	public override void RemoveFromEntity(ref GameEntity entity)
	{
		entity.RemoveHealth();
	}
}
```
```csharp
[RequireComponent(typeof(GameEntityBehaviour))]
public class PlayerComponentBehaviour : GameComponentBehaviourBase
{
	public override void AddToEntity(ref GameEntity entity)
	{
		entity.isPlayer = true;
	}

	public override void RemoveFromEntity(ref GameEntity entity)
	{
		entity.isPlayer = false;
	}
}
```
<br>
And also, for context will be generated a few base classes:

```csharp
public abstract class GameComponentBehaviourBase : MonoBehaviour
{
	public abstract void AddToEntity(ref GameEntity entity);

	public abstract void RemoveFromEntity(ref GameEntity entity);
}
```

<br>
and:

```csharp
public class GameEntityBehaviour : EntityBehaviourBase
{
	[SerializeField] private GameComponentBehaviourBase[] _componentBehaviours;
	private GameEntity _entity;

	public GameEntity Entity => _entity;
#if DEBUG
	private void Awake()
	{
		var actualComponentBehaviours = GetComponents<GameComponentBehaviourBase>();
		if (actualComponentBehaviours.Length != _componentBehaviours.Length)
		{
			Debug.LogError("Not all component behaviours are added to the entity!");
		}
	}
#endif

	public override void Register()
	{
		_entity = Contexts.sharedInstance.game.CreateEntity();
		foreach (var component in _componentBehaviours)
		{
			component.AddToEntity(ref _entity);
		}
	}

	public override void CollectComponentsFromGameObject()
	{
		_componentBehaviours = GetComponents<GameComponentBehaviourBase>();
	}
}
```

```csharp
public abstract class EntityBehaviourBase : MonoBehaviour
{
	public abstract void Register();
	public abstract void CollectComponentsFromGameObject();
}
```


🔴 TODO: a button in `CustomInspector` for `GameEntityBehaviour`, which will call the `CollectComponentsFromGameObject()` method

---

And the registration of components is not in the Start method specifically to call them explicitly in the corresponding system. And also it will help to avoid problems with the order of method calls of game objects

```csharp
public sealed class RegisterEntityBehavioursSystem : IInitializeSystem
{
	private readonly Contexts _contexts;

	public InitializeSceneBehavioursSystems(Contexts contexts)
	{
		_contexts = contexts;
	}

	public void Initialize()
	{
		foreach (var behaviour in _contexts.services.BehavioursService.AllBehaviours)
		{
			behaviour.Register();
		}
	}
}
```

🔴 TODO: `BehavioursService`

🔴 TODO: if component in multiple contexts – add prefix with context name

🔴 TODO: I have no idea what method `RemoveFromEntity()` can be used for yet, but let it be

🔴 TODO: `RegisterStrategy` enum:
- Initialize – simple method, that must be called in `InitializeEntityBehavioursSystem` (by default)
- OnStart – just register all in Unity's `Start()` method

🔴 TODO: Add derived class, that will self-initialize on start (mb instead of RegisterStrategy enum)
- upd: this can be implemented without separate generator (surprising)
```csharp
public class InitializeGameEntityOnStartBehaviour : GameEntityBehaviour
{
	private void Start() => Initialize(Contexts.sharedInstance);
}

```