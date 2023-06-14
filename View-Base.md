add-on for built-in event attribute

in:
```csharp
[Game] [Event(Self)] public sealed class PositionComponent : IComponent { public Vector3 Value; }
```

out:
```csharp
public abstract class PositionViewBase : MonoBehaviour, IPositionListener
{
	public void Register(GameEntity entity)
	{
		entity.AddPositionListener(this);

		if (entity.hasPosition)
		{
			OnPosition(entity, entity.Position.Value);
		}
	}

	public abstract void OnPosition(GameEntity entity, Vector3 value);
}

```