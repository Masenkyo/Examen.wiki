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
        BrokenFlipper(max: chanceOfBreaking); 
        
    if (brokenFlipper)
        FixBrokenFlipper(clickGoal);
} 
```

InputRotations is the function that looks at the horizontal inputs of the controller and moves the flippers accordingly.

```
void InputRotations() => rigidbody.angularVelocity = DesiredHorizontalMovement < 0 && !brokenFlipper
    ? rotateSpeed * -DesiredHorizontalMovement
    : DesiredHorizontalMovement > 0 && !brokenFlipper
        ? -rotateSpeed * DesiredHorizontalMovement
        : 0;
```

The BrokenFlipper function makes a random chance to break a flipper, this creates more interaction with everyone and need to have more teamwork.

```
void BrokenFlipper(int min = 0, int max = 20)
{
    if (UnityEngine.Random.Range(min, max) != 0)
    {
        doOnce = true;
        return;
    }

    brokenFlipper = true;
    doOnce = true;
    
    currentSliderbar = Instantiate(sliderBar, transform.position + new Vector3(0,1,0), new Quaternion(0,0,0,0), transform.parent);
}
```

The ActiveFlippers function activates flippers that come in it's area to reduce lag.

```
void ActiveFlippers()
{
    float lowLimit = Camera.main.ScreenToWorldPoint(new Vector2(0, -Screen.height)).y;
    float highLimit = Camera.main.ScreenToWorldPoint(new Vector2(0, Screen.height)).y + 1;
    
    rigidbody.simulated = transform.position.y >= lowLimit && transform.position.y <= highLimit;
    
    if (brokenFlipper && transform.position.y > highLimit || transform.position.y < lowLimit)
    {
        brokenFlipper = false;
        doOnce = false;
        Destroy(currentSliderbar);
        currentSliderbar = null;
    }
    
    if (!rigidbody.simulated || brokenFlipper)
        transform.rotation = Quaternion.Euler(0, 0, 0);
}
```

The FixBrokenFlipper makes it possible to repair the broken flippers by mashing buttons with everyone, if the clickingGoal has been reached, the flipper will be repaired.  
The difficulty to repair the flipper scales with how many players you're playing with.

```
void FixBrokenFlipper(float clickingGoal)
{
    if (time > 0)
        time -= Time.deltaTime * repairDifficulty * PlayerManager.Players.Count;
    
    if (Gamepad.all.Any(_ => _.buttonSouth.wasPressedThisFrame))
        time += 1;
    
    if (currentSliderbar.GetComponentsInChildren<Image>().First(_ => _.sprite) is var image)
        image.fillAmount = time / clickingGoal;
    
    if (time > clickingGoal)
    {
        brokenFlipper = false;
        time = 0;
        doOnce = false;
        Destroy(currentSliderbar);
        currentSliderbar = null;
    }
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
    if (brokenFlipper)
        return;
    if (InputJoystickMovement == Vector3.zero)
        return;
    
    var DirTo1 = (point1.position - (Vector3)rigidbody.position).normalized; 
    var DirTo2 = (point2.position - (Vector3)rigidbody.position).normalized;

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
        rigidbody.position += (Vector2)(closest - (Vector3)rigidbody.position).normalized * step;
    }
    else
        rigidbody.position = closest;
    
}
```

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
