### Table of contents
---
- Features
  - [Lobby & Gamemanager](#lobby-&-gamemanager)
  - [Flippers](#flippers)
  - [Moving Flipper](#moving-flipper)
  - [Level System](#levelsystem)
  - [Cutscene](#cutscene)
  - [Ball](#ball)
  - [Phases](#phases)
  - [Random Sprites](#random-sprites)
  - [Camera](#camera)
  - [Moving Obstacle](#moving-obstacle)
  - [Progress Bar](#progress-bar)
  - [Checkpoint](#checkpoint)
  - [Settings](#settings)
  - [Power-ups](#powerups)

## Lobby & Gamemanager
Technically, the lobby is a separate scene that holds all of the relevant UI and the player objects ("avatars"). The script for the lobby is a 'singleton' and runs in 'DontDestroyOnLoad', because it has to persist into the game scene. This is because the 'lobby players' are also displayed in the in-game view.

The main piece of code for the lobby is the LobbyManager class, along side it is a smaller class named PlayerManager. The purpose of the LobbyManager is handling player connection/disconnection and broadcasting relevant events, whereas the purpose of the PlayerManager, more specifically, is to track which player is the current 'king', which is the oldest, whether the players have been added using a controller or keyboard, and what colors have been assigned to them.

```mermaid
---
config:
  layout: dagre
---
flowchart TD
    n1["LobbyManager"] --> n2["Handle Joining/Leaving"]
    n1 --- n3["GameStateClass"]
    n3 --> n4@{ label: "Broadcast 'gamestate' events" }
    n5["GameManager"] --> n6["Distribute flippers among players"] & n8@{ label: "Handle 'incoming flipper' pointers" } & n9["Handle ball reset"] & n10["Handle winning & returning to lobby"] & n11["Handle flipper controls"]
    n4 -. 'game started' message received .-> n6
    n2 -.-> n7["Player join/leave events"]
    n7 -. 'someone joined/left' message received .-> n6
    n4@{ shape: rect}
    n8@{ shape: rect}
    style n2 stroke-width:1px,stroke-dasharray: 1
    style n4 stroke-width:1px,stroke-dasharray: 1
    style n6 stroke-width:1px,stroke-dasharray: 1
    style n8 stroke-width:1px,stroke-dasharray: 1
    style n9 stroke-width:1px,stroke-dasharray: 1
    style n10 stroke-width:1px,stroke-dasharray: 1
    style n11 stroke-width:1px,stroke-dasharray: 1
    style n7 stroke-width:1px,stroke-dasharray: 1
```

## Flippers

The flipper script has multiple features FOR the flipper and only for the flippers. Flippers can rotate and also move, these controls are distributed evenly.  
Flippers get activated when they are in the range of the camera and a bit below the camera too.  
Flippers can occasionally break when they go into the activate range and you will have to try and repair it by continuously clicking the X button with everyone. The difficulty for repairing scales with the amount of players.  

The Update and FixedUpdate update the functions every frame, i used FixedUpdate for the inputs so that people with more frames don't have an advantage over other players.  
In the update it checks for specific scenarios to activate certain functions.

```cs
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

Slider bar gets added for broken flippers and just setting stuff up for the flipper script. Also does some things for the durability part for when the flipper gets broken.

```cs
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

InputRotations is the function that looks at the horizontal inputs of the controller and moves the flippers accordingly. This is only for the rotating part of the flipper since the moving flipper works a bit differently.  

I made the code like this because i always try to make code not too big so the script looks more clean, and using ternary always helps since it's basicly an if and else statement.  

```cs
void InputRotations() => rigidbody.angularVelocity = DesiredHorizontalMovement < 0 && Durability == 1f
        ? rotateSpeed * -DesiredHorizontalMovement
        : DesiredHorizontalMovement > 0 && Durability == 1f
            ? -rotateSpeed * DesiredHorizontalMovement
            : 0;
```

The RngBrokenFlipper function makes a random chance to break a flipper, this creates more interaction with everyone and need to have more teamwork. It uses random.range with adjustable min and max numbers, it then checks for when a specific number comes and if it lands on that number, the flipper will break.  



```cs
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

The ActiveFlippers function activates flippers that come in it's area to reduce lag. This also helps for when you reset, everything can just get reset when things go out of range, which gives you the exact same positions of the flippers again.  

I decided to make the amount of activation area under the screen the same as the size of the screen because it made moving flippers downwards alot easier and it wouldn't have any bad impact on the gameplay.  

I turn off the simulated in rigidbody because other methods like disabling the flipper script were too janky and this seemed to be increasing performance by a bit too. This is because we had alot of points in the polygon collider which lagged the game everytime you moved the flipper, which we now have less of by removing some points and disabling simulated.  

```cs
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
If you click on the X button it gives you +1 progression, if progress hits 10 you will have repaired the flipper.
Every second 1 progress gets removed multiplied by the amount of players and repairDifficulty. This makes it so you have to keep clicking really fast together with your friends to try and repair the flipper.  

```cs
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

## Moving Flipper

The Moving Flipper is a script that inherits the Flipper script, the moving flipper doesn't rotate, but moves horizontally, vertically and diagonally instead. We had some problems with making the points and moving the flipper though. 

The awake checks if it needs the point 3 and 4 for if you only want to be able to move the flipper in 1 direction.  
If you do want to move it in multiple different directions then point 3 and 4 get activated.  

We had trouble with making it be able to move multiple ways since some only want to be able to move to 2 points and some to 3 and 4, so we solved it by making it either be able to do 2 or 4. So lets say you want to go from the left to the right, and when you're on the right you want to be able to go straight down, then you'd have to put point 3 as the second point object, so point 2 and 3 would be the same and then move onto 4. We made it like this since you can also make the third point in the middle of point 1 and 2 for example and then put the 4th point underneath the 3th point to be able to move downwards in the middle like an intersection.  

```cs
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

Updates MoveFlipper and gets the Update from the Flipper script so it will have the same features like the flipper breaking etc.  

```cs
protected override void FixedUpdate()
    {
        base.FixedUpdate();
        MoveFlipper();
    }
```

The MoveFlipper function controls ALL the movement for moving flippers.  
You can move from point to point under certain conditions and if you want to move diagonally right upwards, you'd have to aim your joystick right upwards, it checks which way the joystick is moved to and goes the way it's pointing at.
With how it's made you can even make a T pathway where you can move horizontally and go down and up in the middle which adds some pretty cool possibilitie ingame.  

We wanted to move the flipper with just horizontal inputs again, but that created a problem for the omni movement since that also goes up and down and diagonally, so we had to struggle with making it be able to input any direction and go in that direction if the points allow it. This also created a nice feel for the game since the more you aim towards where you want to go the faster it will move.  

```cs
void MoveFlipper()
{
    if (Durability < 1f)
        return;
    if (InputJoystickMovement == Vector3.zero)
        return;
    
    var left = point1.position;
    var right = point2.position;
    Vector3? bottom = point3 != null ? point3.position : null;
    Vector3? mid = point4 != null ? point4.position : null;
    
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
        // Move self
        rigidbody.position += (Vector2)(closest - (Vector3)rigidbody.position).normalized * step;
    }
    else
        rigidbody.position = closest;
}
```

## LevelSystem

The LevelSystem script creates the whole layout of the game, this is done by creating multiple level prefabs and putting them under eachother in random orders.

The InstantiateLevels function calculates where every level prefab will get placed in order, the amount of levels and the gaps between the levels can be changed with variables in the inspector.  
The levels that are getting placed are randomized, except for the end level, which gets added ontop of the amount of levels that are getting placed and always gets put at the bottom of the whole level.  

First i wanted to try adding the end level in the same for loop, but quickly realised that i could just use a formula to calculate where to put the end level scaling with amount of levels and gaps between levels.  

```cs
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

```cs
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

```cs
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

```mermaid
flowchart TD
    n3["Ball gets enabled"] --> n10["disable particle effect"] & n11["get random sprite"]
    n1["Ball hits collider"] --> n2["gets damage depending on velocity"]
    n4["leaves screen on x axis"] --> n5["gets teleported to other side of the screen"]
    n6["sprite gets assigned"] --> n1 & n4
    n5 --> n1
    n2 --> n7["damage hits zero"]
    n7 --> n8["ball gets disabled"]
    n8 --> n9["enable particle effect"] & n12["reset position to spawn point"]
    n11 --> n6
    n12 --> n3
```

The ball has a durability property when it's getter is accessed the `??=` operator checks if the `_durability` is null (`_durability` is made nullable with the `float?` syntax). If it isn't null it isn't set to maxDurability and the value `_durability` is just returned normally. When the setter is called a check is performed to see if the value is smaller than 0 the `Disable` event gets invoked.

```cs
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

When the ball collides with an object a check is performed to see if the velocity is high enough so the ball can get damaged, if this check isn't performed the ball would get damage after falling for the slightest amount. 
If the ball falls from a big enough distance the `impactVelocity.magnitude` value gets subtracted from `Durability` value. The impactVelocity is a vector which is why you'll need the magnitude to use it as a scalar value.

```cs
void OnCollisionEnter2D(Collision2D collision)
{
    if (impactVelocity.magnitude > damagableVelocity)
    {
        Durability -= impactVelocity.magnitude;
    }
}
```
The EnableBall function enables all of the components of the ball object. `canSpawn` so there is an indicator to respawn it. `ResetPhases()` to reset the shader on the ball. Read more at the [Phases](#phases) part. The particleSystem which is on the ball gets stopped so it doens't look like the ball breaks when it spawns. The Durability is set back to its maximum durability and the coroutine `WaitForDrop()` is started. This waits for the camera to get back to the top. Also when `EnableBall()` all [powerups](#powerups) are reset to their original state.

```cs
void EnableBall()
{
    foreach (var p in Powerup.allPowerups)
        p.SetPowerup();
    GetComponent<ParticleSystem>().Stop();
    spriteRenderer.color = Color.red;
    spriteRenderer.enabled = true;
    rigidBody.linearVelocity = Vector3.zero;
    rigidBody.angularVelocity = 0;
    phases.ResetPhases();
    Durability = maxDurability;
    StartCoroutine(WaitForDrop());
}
```
`DisableBall()` does almost the same things but in reverse. First if a powerup was activated it gets canceled. Read more about this at the [powerup](#powerups) part. The spriteRenderer is disabled and rigidbody.simulated gets turned off. Also all of the velocities are set to 0 so the ball doesn't fly away when it respawns.

```cs
void DisableBall()
{
    foreach (var p in Powerup.allPowerups)
    {
        p.OnCancel.Invoke();
    }
    spriteRenderer.enabled = false;
    rigidBody.simulated = false;
    rigidBody.linearVelocity = new(0, 0);
    rigidBody.angularVelocity = 0;
    GetComponent<ParticleSystem>().Play();
}
```

The edge is the width of the screen converted to world space using `ScreenToWorldPoint()`. To get the other side of the screen the value is just reversed and because it is in world space it isn't offscreen. For example if the edge of the screen is at position 6 and because the center is 0, -6 is the other side. When it would be screen position and the edge is at 1920 if you inverted it you get -1920 which would be way too far off screen.

When the ball passes this point + an offset of 1 its position gets set to the other side of the screen.

```cs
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

## Phases

The ball shows different sprites depending on how much damage it has taken. This is managed in the Phases script with the use of a custom shader.

In the Update the durability gets normalized to 1, if the durability is below half of the damage it switches over to another instance of the shader. The durability value gets split up into two "parts" this way one value can be used in two instances of the shader.

```cs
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

The phases shader has 2 textures phase1 and phase2. These phase textures are used to show the different damage levels on the ball. These get mapped to the uv of the ball in the vertex shader. If they aren't mapped to the uv the textures won't display correctly or not even at all on the mesh of the ball. (or sprite). `UnityObjectToClipPos()` moves the vertex positions into the clip space. Clip space is the space which graphics API's like openGL use to position the vertices of the mesh (or sprite). They range from -1 to 1 so it is easier to calculate for the GPU.

```cpp
v2f vert (appdata v)
{
    v2f o;
    o.vertex = UnityObjectToClipPos(v.vertex);
    o.uv = v.uv;
    return o;
}
```

In the fragment shader the 2 textures are interpolated between using the `lerp()` function after which it gets multiplied by the color value for if you want to color the sprite in another color just like how default unity sprites have a color picker were you can change their colors. The fragment shader is a shader which gets called for every pixel on the mesh (or sprite). So if the sprite is 100 x 100 the fragment shader gets called 10000 times. This is why its preferable to program without branches in (fragment) shaders.

```cpp
fixed4 frag (v2f i) : SV_Target
{
    fixed4 phase1 = tex2D(_Phase1, i.uv);
    fixed4 phase2 = tex2D(_Phase2, i.uv);
    return lerp(phase2, phase1, _DamageAmount) * _Color;
}
```

## Random Sprites

When the ball (re)spawns the `RandomItem()` function is called. It chooses a random item from the itemSprites list. The item struct has a list of textures and an enum called ItemName, this enum contains all of the sprite names of the balls. It also changes the particle in the particle effect to a piece of the current sprite.

![item sprites phases](https://github.com/user-attachments/assets/6e8c01c3-ff2e-4ffe-a8c4-a777e10c2770)


```cs
struct Item
{
    public ItemName name;
    public Texture[] phases;
}
```
```cs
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
In `Start()` the `RandomItem()` function gets called. It also gets added the Enable event in ball.

```cs
void Start()
{
    Ball.reference.Enable.AddListener(RandomItem);
    phasesManager = GetComponent<Phases>();
    RandomItem();
}
```

## Camera

The camera follows the ball through the level. When the distance between the camera and the ball is bigger than .5 it moves towards the ball. Depending on the distance the camera moves faster. If the trackingObject isn't the ball it locks in place until the trackingObject is the ball again.

```cs
void Update()
{
    float? some = FindObjectsByType<CameraZone>(FindObjectsSortMode.None).FirstOrDefault(_ => _.GetComponent<Collider2D>().bounds.Contains(ball.transform.position) &&
            _.transform.position.y < ball.transform.position.y)?.transform.position.y;
        
        var target = some ?? ball.transform.position.y;
        var moveDir = (target - Camera.main.transform.position.y) switch { > 0 => 1, < 0 => -1, _ => 0 };
        var distance = Mathf.Abs(target - Camera.main.transform.position.y);
        
        speed = (speed > 0.3f && distance < 2f) ? ball.rigidBody.linearVelocity.magnitude * 0.9f : 40;

        if (distance > 0.5f)
            Camera.main.transform.position += new Vector3(0, moveDir * (speed * Time.deltaTime));
}
```

## Moving Obstacle

The moving obstacle has a list of points it moves to, when the list is empty it stays in place. When it gets close enough to the `pathIndex` gets increased unless it is the last in the `pathIndex`, when its the last it goes back to 0 so it loops.

```cs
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

When the ball hits the obstacle its durability is set to 0, and in the property of the ball the disable event gets called.

```cs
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

```cs
progressBar = GetComponent<Image>();
indicatorSize = progressBar.rectTransform.localScale.x * indicatorScale;
begin = progressBar.rectTransform.position.y + (progressBar.rectTransform.rect.height / 2);
end = progressBar.rectTransform.position.y - (progressBar.rectTransform.rect.height / 2);
indicator.transform.localScale = new Vector2(indicatorSize, indicatorSize);
indicator.rectTransform.position = new Vector2(indicator.rectTransform.position.x - progressBarectTransform.rect.width / 2, end);
```

There is also a begin and an end in the level itself which gets converted to the begin and end on the progressbar.

```cs
float ConvertRange(float oldValue, float oldMin, float oldMax, float newMin, float newMax)
{
    float oldRange = (oldMax - oldMin);
    float newRange = (newMax - newMin);
    return (((oldValue - oldMin) * newRange) / oldRange) + newMin;
}
```

https://github.com/user-attachments/assets/5378ecdf-92f0-4e7a-913c-eb875fe4fa7f

## Checkpoint

If the ball lands on a checkpoint and it isn't hit yet this checkpoint becomes the new spawn point. If the checkpoint position is < 0 on  the x axis the ball 'rolls' to the left, and else it 'rolls' to the right.

```cs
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

```cs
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

The Pause function disables or enables the pause screen depending on if the bool is active or inactive. It sets the `Time.timeScale` to 0 so everything stops.

```cs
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

```mermaid
flowchart TD
    n2["Setup powerup"] --> n3["check effect"]
    n3 --> n4["random effect"] & n5["positive effect"] & n6["negative effect"]
    n5 --> n7["set color according to effect"]
    n7 --> n10["add effect to collide event"]
    n8["Collide with powerup"] --> n9["remove from collide event"]
    n9 --> n11["disable sprite renderer & collider"]
    n11 --> n12["ball breaks"]
    n12 --> n13["ball respawn"]
    n13 --> n14["reset powerup"]
    n4 --> n15["pick random effect"]
    n6 --> n7
    n15 --> n7
```

```cs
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

```cs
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

The color blind effect is achieved by a custom shader which turns all the colors on screen into a gray scale variant. If you want more information about how the fragment shader works go look at the [phases]() shader.

Unity has something called a GrabTexture which is a capture of the screen. The colors of the screen are multiplied with a gray color using the dot product.

```cpp
fixed4 frag (v2f i) : SV_Target
{
    float4 color = tex2D(_GrabTexture, i.uv);
    float gray = dot(color.rgb, float3(0.299, 0.587, 0.114));
    float4 graycolor = float4(gray, gray, gray, color.a);
  
    return graycolor;
}
```

This shader is applied to a UI image which gets turned on or off depending on if the color blind effect is active.
