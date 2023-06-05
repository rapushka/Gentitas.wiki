**Generates** – `MonoBehaviour` for component
<br>
A very basic generator. Even the [base tutorial](https://github.com/sschmid/Entitas/wiki/Custom-Code-Generator-Tutorial) deals with a similar generator

<br>
Example: for components

```csharp
[Game] [Behaviour] public sealed class HealthComponent : IComponent { public int Value; }
[Game] [Behaviour] public sealed class PlayerComponent : IComponent { }
```

<br>
will be generated accordingly:

```csharp
[RequireComponent(typeof(GameEntityBehaviour))]
public class HealthComponentBehaviour : GameComponentBehaviourBase
{
	[SerializeField] private int _value;

	public override void AddToEntity(ref GameEntity entity)
	{
		entity.AddHealth(_value);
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
}
```
<br>
And also, for context will be generated:

```csharp
public abstract class GameComponentBehaviourBase : MonoBehaviour
{
	public abstract void Authorize(ref GameEntity entity);
}
```

<br>
and:

```csharp
public class GameEntityBehaviour : EntityBehaviourBase
{
	[SerializeField] private GameAuthority[] _authorities;

	public GameEntity Entity { get; private set; }

#if DEBUG
	private void Awake()
	{
		var actualAuthorities = GetComponents<GameAuthority>();
		if (actualAuthorities.Count != _authorities.Count)
		{
			Debug.LogError("Not all authorings are added to the entity!");
		}
	}
#endif

	public override void Register()
	{
		Entity = Contexts.sharedInstance.game.CreateEntity();
		foreach (var authority in _authorities)
		{
			authority.Authorize(ref Entity);
		}
	}

	public override void CollectAuthoringsFromGameObject()
	{
		_authorities = GetComponents<GameAuthority>();
	}
}
```

```csharp
public abstract class EntityBehaviourBase : MonoBehaviour
{
	public abstract void Register();
	public abstract void CollectAuthoringsFromGameObject();
}
```

<br>
It is also planned to have a button in `CustomInspector` for `GameEntityBehaviour`, which will call the `CollectAuthoringsFromGameObject()` method
<br>
TOOD: `CustomInspector` for `GameEntityBehaviour`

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
		foreach (var behaviour in _contexts.services.AuthoringsService.GetAllAuthorings())
		{
			behaviour.Register();
		}
	}
}
```

TODO: `AuthoringsService`

<br>
TODO: `RegisterStrategy` enum:
- Initialize – simple method, that must be called in `InitializeEntityBehavioursSystem` (by default)
- OnStart – just register all in Unity's `Start()` method

TODO: if component in multiple contexts – add prefix with context name