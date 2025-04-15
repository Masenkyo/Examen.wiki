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

## Damage Phases
The Damage Phases are handled by the script of the same name.
```cs
void Update()
    {
        durability = ball.Durability / ball.getMaxDurability;
        Debug.Log(durability);
        if(durability > 0.5f)
        {

            float difference = 1 - durability;
            float relativeDifference = difference / 0.5f;

            spriteRenderer.material.SetFloat("_DamageAmount", relativeDifference);
        }
        else
        {
            float difference = 0.5f - durability;
            float relativeDifference = difference / 0.5f;

            spriteRenderer.material = materials[1];
            spriteRenderer.material.SetFloat("_DamageAmount", 2 * durability);
        }
        Debug.Log(durability);
    }
```
First the `ball.Durability` value gets normalized between 1 and 0, when the value is between 1 and 0.5 the first shader (or phase) gets affected. If below 0.5 it goes to the next phase. 1 - 0.5 and 0.5 - 0 are converted to 1 - 0 for both phases so they can be used in the shader which uses a range of 1 - 0.

## Damage Shader
This is the shader the Damage Phases uses.
```hlsl
_Phase1 ("Phase1Texture", 2D) = "white" {}
_Phase2 ("Phase2Texture", 2D) = "white" {}
_DamageAmount("DamageAmount", Range(0.0, 1.0)) = 1.0
```
The shader takes 3 variables (well also a color value but it isn't really used). The 2 textures which are interpolated between using the `_DamageAmount`.
```hlsl
v2f vert (appdata v)
            {
                //these names are generated by unity
                v2f o;
                o.vertex = UnityObjectToClipPos(v.vertex);
                o.uv = v.uv;
                return o;
            }
```
In the vertex shader the uv gets mapped to the vertices so it displays it correctly on the object.
```hlsl
fixed4 frag (v2f i) : SV_Target
            {
                fixed4 phase1 = tex2D(_Phase1, i.uv);
                fixed4 phase2 = tex2D(_Phase2, i.uv);

                return lerp(phase2, phase1, _DamageAmount) * _Color;
            }
```
In the fragment shader the textures get mapped to the uv and are interpolated using the lerp function.

## Progress Bar
```cs
 void Awake()
    {
        progressBar = GetComponent<Image>();
        indicatorSize = progressBar.rectTransform.localScale.x * indicatorScale;
        begin = progressBar.rectTransform.position.y + (progressBar.rectTransform.rect.height / 2);
        end = progressBar.rectTransform.position.y - (progressBar.rectTransform.rect.height / 2);
        indicator.transform.localScale = new Vector2(indicatorSize, indicatorSize);
        indicator.rectTransform.position = new Vector2(indicator.rectTransform.position.x - progressBar.rectTransform.rect.width / 2, end);
    }
```
In the Awake of the progress bar the right scale and size is set to the inidicator and the bar itself.

```cs
void Update()
    {
        float convertedRange = ConvertRange(ball.position.y, levelBegin.position.y, levelEnd.y, begin, end);
        position = Clamp(convertedRange, begin + 0.1f, end - 0.1f);
        indicator.rectTransform.position = new Vector2(indicator.rectTransform.position.x, position);
    }
```

In the Update the position of the ball is converted to a position on the progressBar. The position on the progress bar is clamped so the indicator won't go off the bar.

```cs
float ConvertRange(float oldValue, float oldMin, float oldMax, float newMin, float newMax)
    {
        float oldRange = (oldMax - oldMin);
        float newRange = (newMax - newMin);
        return (((oldValue - oldMin) * newRange) / oldRange) + newMin;
    }
```
This is how a range gets converted to another range.

## Moving Obstacle
```cs
void Update()
    {
        var targetDirection = (path[pathIndex].position - transform.position).normalized;
        float distance = (path[pathIndex].position - transform.position).magnitude;
        transform.position += targetDirection * (speed * Time.deltaTime);

        if(distance < 0.1f)
        {
            pathIndex++;
            if (pathIndex > path.Count-1) pathIndex = 0;
        }
    }
```
The game object moves to the point at pathIndex until it gets close enough and goes up, when it reaches the end of the array it goes back to the beginning, looping endlessly.