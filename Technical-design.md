## Ball
```cs
public float Durability
    {
        get => _durability ??= maxDurability;
        set
        {
            _durability = value;
            if (value <= 0) Disable.Invoke();
        }
    } float? _durability;
```
Every time the `Durability` property is called the value gets checked, when it is <= 0 the `Disable` event is invoked. 
```cs
void DisableBall()
    {
        spriteRenderer.enabled = false;
        rigidBody.simulated = false;
        rigidBody.linearVelocity = new(0, 0);
        GetComponent<ParticleSystem>().Play();
        canSpawn = true;
    }
```
The Disable event calls DisableBall which gets added in the Awake(), 
```cs
void OnCollisionEnter2D(Collision2D collision)
    {
        if (impactVelocity.magnitude > damagableVelocity)
        {
            Durability -= impactVelocity.magnitude;
        }
    }
```
The ball gets damage when colliding with any obstacle or paddle and moving fast enough.
