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
The Disable event calls DisableBall which gets added in the Awake(), the ball also gets disabled and a particle effect gets played.
```cs
void EnableBall()
    {
        canSpawn = false;
        GetComponent<ParticleSystem>().Stop();
        spriteRenderer.color = Color.red;
        rigidBody.simulated = true;
        spriteRenderer.enabled = true;
        rigidBody.linearVelocity = Vector3.zero;
        transform.position = startPosition;
        phases.ResetPhases();
        Durability = maxDurability;
    }

```
When you want the ball to respawn you can call `Enable`, the `EnableBall` function gets added to `Enable` in the Awake()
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

## Camera Follow
```cs
 void Update()
    {
        trackingBall = trackingObject.TryGetComponent<Ball>(out var b);

        Vector3 trackDirection = new Vector3(0, Camera.main.transform.position.y) - new Vector3(0, trackingObject.transform.position.y);
        trackDirection.z = 0;
        distanceY = (new Vector3(0, ballObject.transform.position.y) - new Vector3(0, Camera.main.transform.position.y)).magnitude;
        float distanceCamLockY = (new Vector3(0, trackingObject.transform.position.y) - new Vector3(0, Camera.main.transform.position.y)).magnitude;    
```
at the start of each frame the direction to the ball and the distance between the ball and camera are calcualted.
```cs
        speed = (speed > 0.1f && distanceY < 2f) ? ballObject.GetComponent<Ball>().rigidBody.linearVelocity.magnitude * 0.9f : 
            catchupSpeed = distanceY > (LevelSystem.instance.gapBetweenLevels * LevelSystem.instance.amountOfLevels) ? 200 : 40;
```
The speed gets calculated depending on the magnitude between the ball and the camera, if the ball is close the camera speed is just a little bit slower than the ball speed. else (depending on if the distance is bigger than the whole level) is very fast or just regular fast if the camera is still inside of the level bounds.
```cs
        if (distanceY > 0.5f && !stay)
        {
            if(b == null || !b.canSpawn) Camera.main.transform.position -= trackDirection.normalized * (speed * Time.deltaTime);
            if (distanceCamLockY < 0.1 && trackingObject.TryGetComponent<LockPoint>(out _)) stay = true;
        }
        if (!trackingObject.TryGetComponent<LockPoint>(out _)) stay = false;

        if (trackingBall && b.canSpawn) StartCoroutine(MoveUpWithDelay(b, 1f));
    }
```
When the ball is close enough to the camera the camera doesn't move, this way the screen doesn't jitter when the ball stays still or moves very slightly.
```cs
IEnumerator MoveUpWithDelay(Ball b, float delay)
    {
        Vector3 originDirection = new Vector3(0, Camera.main.transform.position.y) - new Vector3(0, b.startPosition.y);
        if (originDirection.magnitude < 2) b.Enable.Invoke();
        yield return new WaitForSeconds(delay);
        Camera.main.transform.position -= originDirection.normalized * (speed * Time.deltaTime);
    }
```
This moves the camera back to the ball after it "breaks" with a delay.