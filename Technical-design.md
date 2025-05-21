# Technical Design

## Flippers

The Flipper script rotates the flippers.

The Update and FixedUpdate update the functions every frame, i used FixedUpdate for the inputs so that people with more frames don't have an advantage over other players.  
In the update it checks for specific scenarios to activate certain functions.

```
protected virtual void FixedUpdate() => InputRotations();
    
protected virtual void Update()
{
    ActiveFlippers();
    
    if (rigidbody.simulated && Follow.reference.enabled && !doOnce)
        RngBreakFlipper(max: chanceOfBreaking); 
        
    if (Durability < 1f)
        RepairProgression();
} 
```

Slider bar gets added for broken flippers and just setting stuff up for the flipper script.

```
protected virtual void Awake()
{
    rigidbody = GetComponent<Rigidbody2D>();
    collider = GetComponent<Collider2D>();
    AllFlippers.Add(this);
    
    // setup repairing/breaking
    OnDurabilityChanged += (oldVal, newVal) =>
    {
        // got repaired
        if (oldVal < 1f && newVal == 1f)
        {
            progress = 0;
            doOnce = false;
            Destroy(currentSliderbar);
            Destroy(createdRepairPrompt);
            currentSliderbar = null;
        }

        // got broken
        if (newVal < 1f && oldVal == 1f)
        {
            currentSliderbar = Instantiate(sliderBar, transform.position + new Vector3(0,1,0), new Quaternion(0,0,0,0), transform.parent);
            createdRepairPrompt = Instantiate(RepairPrompt, transform.position, Quaternion.identity);
        }
        
        // reflect
        if (newVal < 1f)
            currentSliderbar.GetComponentsInChildren<Image>().First(_ => _.sprite != null).fillAmount = newVal / 1f;
    };
}
```

InputRotations is the function that looks at the horizontal inputs of the controller and moves the flippers accordingly.

```
void InputRotations() => rigidbody.angularVelocity = DesiredHorizontalMovement < 0 && Durability == 1f
        ? rotateSpeed * -DesiredHorizontalMovement
        : DesiredHorizontalMovement > 0 && Durability == 1f
            ? -rotateSpeed * DesiredHorizontalMovement
            : 0;
```

The RngBrokenFlipper function makes a random chance to break a flipper, this creates more interaction with everyone and need to have more teamwork.

```
void RngBreakFlipper(int min = 0, int max = 20)
{
    if (Random.Range(min, max) != 0)
    {
        doOnce = true;
        return;
    }

    Durability = 0f;
    doOnce = true;
}
```

The ActiveFlippers function activates flippers that come in it's area to reduce lag.

```
void ActiveFlippers()
{
    float lowLimit = Camera.main.ScreenToWorldPoint(new Vector2(0, -Screen.height)).y;
    float highLimit = Camera.main.ScreenToWorldPoint(new Vector2(0, Screen.height)).y + 1;
    
    rigidbody.simulated = transform.position.y >= lowLimit && transform.position.y <= highLimit;
    
    if (Durability < 1f && transform.position.y > highLimit || transform.position.y < lowLimit)
    {
        Durability = 1f;
        doOnce = false;
        Destroy(currentSliderbar);
        currentSliderbar = null;
    }

    if (!rigidbody.simulated || Durability < 1f)
        transform.rotation = Quaternion.Euler(0, 0, 0);
}
```

The RepairProgression makes it possible to repair the broken flippers by mashing buttons with everyone, if the clickingGoal has been reached, the flipper will be repaired.
The difficulty to repair the flipper scales with how many players you're playing with.

```
protected float Durability
{
    get => _durability;
    set
    {
        value = Mathf.Clamp(value, 0f, 1f);
        OnDurabilityChanged(_durability, value);
        _durability = value;
    }
} float _durability = 1f;
public Action<float, float> OnDurabilityChanged = (oldVal, newVal) => { };

// Fix the flippers that have been broken
void RepairProgression()
{
    if (progress > 0)
        progress -= Time.deltaTime * repairDifficulty * PlayerManager.Players.Count;
    
    if (Gamepad.all.Any(_ => _.buttonSouth.wasPressedThisFrame) || Input.GetKeyDown(KeyCode.B))
        progress += 1;

    Durability = progress / clickGoal;
}
```

## Moving Flipper

The Moving Flipper is a script that inherits the Flipper script, the moving flipper doesn't rotate, but moves horizontally, vertically and diagonally instead.

The awake checks if it needs the point 3 and 4 for if you only want to be able to move the flipper in 1 direction.  
If you do want to move it in multiple different directions then point 3 and 4 get activated.

```
protected override void Awake()
{
    base.Awake();
    
    var a = GetComponent<LineRenderer>();
    a.SetPosition(0, point1.position);
    a.SetPosition(1, point2.position);
    a.SetPosition(2, point3 != null ? point3.position : point1.position);
    a.SetPosition(3, point4 != null ? point4.position : point2.position);
    lr = a;
    // rigidbody.position = point1.position;

    if (a.GetPosition(1) == a.GetPosition(2))
    {
        Vector3[] posses = new Vector3[a.positionCount];
        a.GetPositions(posses);
        var aslist = posses.ToList();
        aslist.RemoveAt(1);
        a.SetPositions(aslist.ToArray());
    }
}
```

Updates MoveFlipper and gets the Update from the Flipper script

```
protected override void FixedUpdate()
    {
        base.FixedUpdate();
        MoveFlipper();
    }
```

The MoveFlipper function controls ALL the movement except for rotations.  
You can move from point to point under certain conditions and if you want to move diagonally right upwards, you'd have to aim your joystick right upwards, it checks which way the joystick is moved to and goes the way it's pointing at.

```
void MoveFlipper()
{
    if (Durability < 1f)
        return;
    if (InputJoystickMovement == Vector3.zero)
        return;
    
    var left = point1.position;
    var right = point2.position;
    Vector3? bottom = point3 != null ? point3.position : null;
    Vector3? mid = point4 != null ? point4.position : null;//
    
    bool leftright = Vector3.Distance((left - (Vector3)rigidbody.position).normalized, (left - right).normalized) < 0.1f;

    bool middown = false;
    if (bottom != null && mid != null)
        middown = Vector3.Distance(((Vector3)bottom - (Vector3)rigidbody.position).normalized, ((Vector3)bottom - (Vector3)mid).normalized) < 0.05f;
    
    if (mid != null && bottom != null && (Vector3.Distance(rigidbody.position, (Vector3)mid) < 0.1f || Vector3.Distance(rigidbody.position, (Vector3)bottom) < 0.1f))
        middown = true;
    if (Vector3.Distance(rigidbody.position, left) < 0.1f || Vector3.Distance(rigidbody.position, right) < 0.05f)
        leftright = true;
    
    List<Vector3> options = new();
    if (leftright)
        options.AddRange(new[] { left, right });
    if (middown)
        options.AddRange(new[] { (Vector3)mid, (Vector3)bottom });

    if (options.Count == 0)
        return;
    
    var closest = options.OrderBy(_ => Vector3.Distance(InputJoystickMovement, (_ - (Vector3)rigidbody.position).normalized )).First();

    if (Time.deltaTime * movementSpeed * InputJoystickMovement.magnitude is { } step
        && Vector3.Distance(rigidbody.position, closest) > step)
    {
        // Move anything on top of us?
        if (!gameObject.name.ToLower().Contains("curved"))
        {
            ContactPoint2D[] contacts = new ContactPoint2D[10];
            collider.GetContacts(contacts);
            var list = contacts.Where(_ => _.rigidbody is not null).ToList();
            foreach (var contact in list)
                if (rigidbody.OverlapPoint(contact.point + Vector2.down / 5))
                {
                    var match = (Vector2)(closest - (Vector3)rigidbody.position).normalized * step / Time.deltaTime;

                    contact.rigidbody.angularVelocity /= 1 + 1f * Time.deltaTime;

                    if (Mathf.Abs(contact.rigidbody.linearVelocityX) < Mathf.Abs(match.x))
                        contact.rigidbody.linearVelocityX = match.x;
                    if (Mathf.Abs(contact.rigidbody.linearVelocityY) < Mathf.Abs(match.y))
                        contact.rigidbody.linearVelocityY = match.y;
                } 
        }

        // Move self
        rigidbody.position += (Vector2)(closest - (Vector3)rigidbody.position).normalized * step;
    }
    else
        rigidbody.position = closest;
}
```

```mermaid
---
config:
  theme: redux
  layout: dagre
---
flowchart TD
    A(["Input Joystick"]) --> B["Rotating Flipper"] & n1["Moving Flipper"]
    B --> C["Horizontal Input"]
    C --> n2["Rotating Left"] & n3["Rotating Right"]
    n1 --> n6["Input direction"]
    n6 --> n5@{ label: "<ol class=\"scrollerInner__36d07\" aria-label=\"Messages\" in=\"\" role=\"list\" data-list-id=\"chat-messages\" tabindex=\"0\" style=\"border-style:\"><li id=\"chat-messages-1331276189725102173-1372905998146343072\" class=\"messageListItem__5126c\" aria-setsize=\"-1\" style=\"border-style:\"><div class=\"message__5126c\" role=\"article\" data-list-item-id=\"chat-messages___chat-messages-1331276189725102173-1372905998146343072\" tabindex=\"-1\" aria-setsize=\"-1\" aria-roledescription=\"Message\" aria-labelledby=\"message-username-1372905196090556456\" style=\"border-style:\"><div class=\"contents_c19a55\" style=\"border-style:\"><div id=\"message-content-1372905998146343072\" class=\"markup__75297\" style=\"border-style:\"><span style=\"border-style:\">The speed at which the flipper moves towards the desired destination point depends on how closely aligned your joystick input direction is with the direction towards said destination point</span></div></div></div></li></ol>" }
    n7["Flipper breaks"] --> n8@{ label: "Can't move or rotate" }
    n8 --> n9["Pressing X button to repair"]
    n9 --> n10["ClickingGoal reached = repaired Flipper"]
    n11["Active Flippers"] --> A & n7
    n10 --> A
    n12(["In Active Range?"]) --> n11 & n13["Not Active Flippers"]
    n13 --> n14["Broken Flipper Repaired"] & n15@{ label: "Can't move or rotate Flippers" } & n16["Rotation Reset"]
    n5@{ shape: rect}
    n11@{ shape: rounded}
    n15@{ shape: rect}


```

---

## LevelSystem

The LevelSystem script creates the whole layout of the game, this is done by creating multiple level prefabs and putting them under eachother in random orders.

The InstantiateLevels function calculates where every level prefab will get placed in order, the amount of levels and the gaps between the levels can be changed with variables in the inspector.  
The levels that are getting placed are randomized.

```
void Start() => InstantiateLevels();
    

// Instantiate random levels on specified places
void InstantiateLevels()
{
    for (float i = 0; i > amountOfLevels * gapBetweenLevels; i += gapBetweenLevels) 
        Instantiate(Levels[UnityEngine.Random.Range(0, Levels.Count)], new Vector3(0, i, 0), Quaternion.identity);
    Instantiate(EndLevels[UnityEngine.Random.Range(0, EndLevels.Count)], new Vector3(0, amountOfLevels * gapBetweenLevels, 0), Quaternion.identity);
    
    Ready(this); 
}
```

```mermaid
---
config:
  theme: redux
  layout: dagre
---
flowchart TD
    n1["Game Start"] --> n3["Gaps between level gets set"] & n4["Amount of levels get set"]
    n3 --> n2["Spawn Prefabs of levels in random order"]
    n4 --> n2
    n2 --> n5["End level spawns"]
    n1@{ shape: rounded}
```

---

## Cutscene

The Cutscene script shows the entire level before you can play, so you can prepare on what is coming.

The startCutscene Action moves the camera upwards to give a preview of the level until it has reached it's destination.  
Once it reaches it's destination it will call an event and enables the Camera Follow script and disable itself, since the Cutscene script isn't needed after the start of the game.

```
public Action startCutscene => transform.position.y < 0
    ? () => transform.position += new Vector3(0, height * Time.deltaTime * speedMultiplier, 0)
    : () =>
    {
        spawnBall.Invoke();
        Follow.reference.enabled = true;
        enabled = false;
    };
```

The Awake function searches the LevelSystem script and then puts itself at the bottom of the level depending on the information the LevelSystem script gives.  
Update updates startCutscene Action;

```
 void Awake()
{
    LevelSystem levelSystem = FindObjectsByType<LevelSystem>(FindObjectsSortMode.None).FirstOrDefault();
    transform.position = new Vector3(transform.position.x, levelSystem.amountOfLevels * levelSystem.gapBetweenLevels, transform.position.z);
}

void Update() => startCutscene();
```

```mermaid
---
config:
  theme: redux
  layout: dagre
---
flowchart TD
    n1["Game Start"] --> n2["Camera spawns at the end level"]
    n2 --> n3["Camera scrolls upwards until destination reached"]
    n3 --> n4["Drops ball"]
    n1@{ shape: rounded}

```

---

## Ball

The ball has a durability property when it's first accessed the durability is set to the max durability. When the durability gets to 0, the Disable event gets called.

```
float maxDurability = 35f;
    public float getMaxDurability
    {
        get => maxDurability;
    }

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
```
void OnCollisionEnter2D(Collision2D collision)
{
    if (impactVelocity.magnitude > damagableVelocity)
    {
        Durability -= impactVelocity.magnitude;
    }
}
```

In the Awake the EnableBall and DisableBall functions get added to the Enable and Disable events.

The EnableBall function enables all of the components of the ball object.

```
canSpawn = false;
GetComponent<ParticleSystem>().Stop();
spriteRenderer.color = Color.red;
spriteRenderer.enabled = true;
rigidBody.linearVelocity = Vector3.zero;
rigidBody.angularVelocity = 0;
phases.ResetPhases();
Durability = maxDurability;
StartCoroutine(WaitForDrop());
```

Waits with dropping the ball after respawning.  
There is also a part for the first time so it doesn't fall too early with the cutscene.

```
IEnumerator WaitForDrop(float waitTime = 3f)
{
    ready = true;
    moveTime = waitTime / 1.2f;

    if (firstTime)
    {
        yield return new WaitForSeconds(beginTime);
        firstTime = false;
    }
        
    yield return new WaitForSeconds(waitTime);
        
    rigidBody.simulated = true;
    ready = false;
}
```

Same with the DisableBall function.

```
spriteRenderer.enabled = false;
rigidBody.simulated = false;
rigidBody.linearVelocity = new(0, 0);
rigidBody.angularVelocity = 0;
GetComponent<ParticleSystem>().Play();
canSpawn = true;
```

When the ball falls out of the screen it gets teleported to the other side of the screen.
```
// this variable gets set in Awake
teleportWidth = Camera.main.ScreenToWorldPoint(new Vector2(Screen.width, 0)).x  + 1;
// then it gets passed to the teleport function
TeleportSideScreen(teleportWidth);
void TeleportSideScreen(float x)
{
    var pos = transform.position;
    pos.x = transform.position.x > x ? -x : transform.position.x < -x ? x : transform.position.x;
    transform.position = pos;
}
```
```mermaid
flowchart TD
    n3["Ball gets enabled"] --> n10["disable particle effect"] & n11["get random sprite"]
    n1["Ball hits collider"] --> n2["gets damage depending on velocity"]
    n4["leaves screen on x axis"] --> n5["gets teleported to other side of the screen"]
    n6["sprite gets assigned"] --> n1 & n4
    n2 --> n7["damage hits zero"]
    n7 --> n8["ball gets disabled"]
    n8 --> n9["enable particle effect"] & n12["reset position to spawn point"]
    n11 --> n6
    n12 --> n3
```

## Phases

The ball shows different sprites depending on how much damage it has taken. This is managed in the Phases script with the use of a custom shader.

In the Update the durability gets normalized to 1, if the durability is below half of the damage it switches over to another instance of the shader.

```
void Update()
{
    durability = ball.Durability / ball.getMaxDurability;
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
}

```

The phases shader has 2 textures phase1 and phase2. These get mapped to the uv of the ball in the vertex shader.
```
v2f vert (appdata v)
{
    v2f o;
    o.vertex = UnityObjectToClipPos(v.vertex);
    o.uv = v.uv;
    return o;
}
```

In the fragment shader the 2 textures are interpolated between.

```
fixed4 frag (v2f i) : SV_Target
{
    fixed4 phase1 = tex2D(_Phase1, i.uv);
    fixed4 phase2 = tex2D(_Phase2, i.uv);
    return lerp(phase2, phase1, _DamageAmount) * _Color;
}
```

## Random Sprites

The ball sprite is randomized every time it spawns. Item is an array of textures.

```
void RandomItem()
{
    Item chosenItem = itemSprites[Random.Range(0, itemSprites.Length)];
    phasesManager.materials[0].SetTexture("_Phase2", chosenItem.phases[0]);
    phasesManager.materials[0].SetTexture("_Phase1", chosenItem.phases[1]);
    phasesManager.materials[1].SetTexture("_Phase1", chosenItem.phases[1]);
    phasesManager.materials[1].SetTexture("_Phase2", chosenItem.phases[2]);
    phasesManager.shard.SetTexture("_MainTex", chosenItem.phases[3]);
    Ball.reference.GetComponent<ParticleSystemRenderer>().material = phasesManager.shard;
}
```

This is added to the enable event in Start

```
void Start()
{
    Ball.reference.Enable.AddListener(RandomItem);
    phasesManager = GetComponent<Phases>();
    RandomItem();
}
```

## Camera

The camera follows the ball through the level. When the distance between the camera and the ball is bigger than .5 it moves towards the ball. Depending on the distance the camera moves faster. If the trackingObject isn't the ball it locks in place until the trackingObject is the ball again.

```
void Update()
{
    trackingBall = trackingObject.TryGetComponent<Ball>(out var b);
    var trackDirection = new Vector3(0, Camera.main.transform.position.y) - new Vector3(0,trackingObject.transform.position.y);
    trackDirection.z = 0;
    distanceY = (new Vector3(0, ballObject.transform.position.y) - new Vector3(0, Camera.main.transform.position.y)).magnitude;
    float distanceCamLockY = (new Vector3(0, trackingObject.transform.position.y) - new Vector3(0,Camera.main.transform.position.y)).magnitude;
    speed = (speed > 0.3f && distanceY < 2f) ? ballObject.GetComponent<Ball>().rigidBody.linearVelocity.magnitude * 0.9f : 40;
    if (distanceY > 0.5f && !stay)
    {
        if(b == null || !b.canSpawn) Camera.main.transform.position -= trackDirection.normalized *(speed * Time.deltaTime);
        if (distanceCamLockY < 0.25f && trackingObject.TryGetComponent<LockPoint>(out _)) stay = true;
    }
    if (!trackingObject.TryGetComponent<LockPoint>(out _)) stay = false;
    if (trackingBall && b.canSpawn)
    {
        b.canSpawn = false;
        StartCoroutine(MoveUpWithDelay(b, 1f));
    }
}
```

## Moving Obstacle

The moving obstacle has a list of points it moves to, when the list is empty it stays in place.

```
void Update()
{
    var targetDirection = (path[pathIndex].position - transform.position).normalized;
    transform.up = -targetDirection;
    float distance = (path[pathIndex].position - transform.position).magnitude;
    if(distance > 0.1f)
        transform.position += targetDirection * (speed * Time.deltaTime);
    else
    {
        pathIndex++;
        if (pathIndex > path.Count - 1) pathIndex = 0;
    }
}
```

When the ball hits the obstacle its durability is set to 0
```
void OnTriggerEnter2D(Collider2D collision)
{
    if(collision.gameObject.TryGetComponent<Ball>(out var ball))
    {
        ball.Durability = 0;
    }
}
```

## Progress Bar

The progress bar shows how far you are in the level. In the Awake the indicator gets placed on the bar. And a begin and end point are defined.

```
progressBar = GetComponent<Image>();
indicatorSize = progressBar.rectTransform.localScale.x * indicatorScale;
begin = progressBar.rectTransform.position.y + (progressBar.rectTransform.rect.height / 2);
end = progressBar.rectTransform.position.y - (progressBar.rectTransform.rect.height / 2);
indicator.transform.localScale = new Vector2(indicatorSize, indicatorSize);
indicator.rectTransform.position = new Vector2(indicator.rectTransform.position.x - progressBarectTransform.rect.width / 2, end);
```

There is also a begin and an end in the level itself which gets converted to the begin and end on the progressbar.

```
float ConvertRange(float oldValue, float oldMin, float oldMax, float newMin, float newMax)
{
    float oldRange = (oldMax - oldMin);
    float newRange = (newMax - newMin);
    return (((oldValue - oldMin) * newRange) / oldRange) + newMin;
}
```

## Checkpoint

If the ball lands on a checkpoint and it isn't hit yet this checkpoint becomes the new spawn point.

```
void Update()
{
    if (!checkPoint) return;
}
private void OnCollisionEnter2D(Collision2D collision)
{
    if(collision.gameObject.TryGetComponent<Ball>(out var ball))
    {
        checkPoint = true;
        flagTransform.transform.eulerAngles = Vector3.zero;
        ball.startPosition = transform.position + new Vector3(transform.position.x < 0 ? 3.2f : -3.2f,1);
    }
}
```

## Settings

Anyone can pause or unpause the game, when they do this a pause menu opens where they can access settings. 
```
void Update()
{
    gameplayAudio.volume = volumeSlider.value;
    foreach (var g in Gamepad.all)
    {
        if (g.startButton.isPressed)
        {
            enabledSettings = g;
        }
    }
    if (enabledSettings == null) return;
    if (enabledSettings.startButton.isPressed != pressed)
    {
        pressed = enabledSettings.startButton.isPressed;
        if(enabledSettings.startButton.isPressed)
        {
            Pause();
        }
    }
}
```

The Pause function disables or enables the pause screen depending on if the bool is active or inactive.

```
public void Pause()
{
    paused = !paused;
    Time.timeScale = paused ? 0 : 1;
    continuteButton.gameObject.SetActive(paused);
    settingsButton.gameObject.SetActive(paused);
    quitButton.gameObject.SetActive(paused);
    if(paused)
    {
        returnFromSettings.gameObject.SetActive(false);
    }
    else
    {
        volumeSlider.gameObject.SetActive(false);
    }
}
```

## Powerups

The power ups give you a good or a bad effect, when placing a power up in the level you can choose between some options, for example you only want good effects but still random.

When the game starts every power up has a set up. This is where the color of the power up is defined and the effect it gives.

```
public void SetPowerup()
{
    Enable();
    Color usedColor = Color.black;
    if (currentEffect == Effects.Random)
    {
        int random = Random.Range(0, 2);
        if (random < 1)
        {
            usedColor = Color.green;
            used = buff;
        }
        else
        {
            usedColor = Color.red;
            used = debuff;
        }
    }
    else if (currentEffect != Effects.Debuff && (currentEffect == Effects.Buff || buffGetInvocationList().ToList().Contains(powerupsDict[currentEffect])))
    {
        usedColor = Color.green;
    }
    else if (currentEffect == Effects.Debuff || debuff.GetInvocationList().ToList().Contain(powerupsDict[currentEffect]))
    {
        usedColor = Color.red;
    }
    GetComponent<SpriteRenderer>().color = usedColor;
}
```

Some effects like the color blind effect use a timer. What happens after the timer gets added to an OnCancel event so when you die the effect gets reverted.

```
void ColorBlind()
{
    IEnumerator colorblind()
    {
        void Once()
        {
            grayscale.gameObject.SetActive(false);
            OnCancel -= Once;
        }
        OnCancel += Once;
        grayscale.gameObject.SetActive(true);
        yield return new WaitForSeconds(10);
        Once();
    }
    StartCoroutine(colorblind());
}
```

The color blind effect is achieved by a custom shader which turns all the colors on screen into a gray scale variant.

Unity has something called a GrabTexture which is a capture of the screen. The colors of the screen are multiplied with a gray color using the dot product.

```
fixed4 frag (v2f i) : SV_Target
{
    float4 color = tex2D(_GrabTexture, i.uv);
    float gray = dot(color.rgb, float3(0.299, 0.587, 0.114));
    float4 graycolor = float4(gray, gray, gray, color.a);
    
    return graycolor;
}
```

This shader is applied to a UI image which gets turned on or off depending on if the color blind effect is active.

```mermaid
flowchart TD
    n2["Setup powerup"] --> n3["check effect"]
    n3 --> n4["random effect"] & n5["positive effect"] & n6["negative effect"]
    n5 --> n7["set color according to effect"]
    n7 --> n10["add effect to collide event"]
    n8["Collide with powerup"] --> n9["remove from collide event"]
    n9 --> n11["disable sprite renderer &amp; collider"]
    n11 --> n12["ball breaks"]
    n12 --> n13["ball respawn"]
    n13 --> n14["reset powerup"]
    n4 --> n15["pick random effect"]
    n6 --> n7
    n15 --> n7
```