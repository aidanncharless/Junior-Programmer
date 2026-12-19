# Devlog 001 — C# FOUNDATIONS & PLAYER MOVEMENT
**project:** Unity Junior Programmer - Prototype 1
**language:** C#
**development environment:** Unity, Visual Studio Code, Git and Github Desktop

## overview.
Within this prototype, I explored the fundamentals of scripting in Unity through 2 exercises: a vehicle movement prototype and my own independent RPG character statistics system. The goal was to build my foundation in reusable gameplay programming, configurable game data and debugging my own code.

## PROTOTYPE 1 - VEHICLE MOVEMENT

### features.
- Code automatic forward movement using the vehicle's Transform component
- Configurable movement speed exposed and accessible within the Unity Inspector.
- Frame-rate-independent movement.
- Git version control for the Unity project and documentation.

### technical Implementation.
The vehicle controller uses Unity's 'Update()' method to simulate constant movement each frame. The direction is represented by 'Vector3.forward', and 'Time.deltaTime' scales the displacement according to the elapsed time.

'''csharp
[SerializeField] private float speed = 20f;

void Update()
{
    transform.Translate(Vector3.forward * speed * Time.deltaTime);
}
'''

Using a serialized private field allows movement speed to be adjusted in the Inspector without exposing it for direct access by other scripts.

## LAB 001 - RPG CHARACTER STATISTICS

An independent RPG statistics exercise where I initialize a character and simulate a single gameplay encounter.

### features.

- Nine character statistics using appropriate C# data types.
- Private fields and configurable starting statistics.
- Simulated health loss, stamina consumption, experience rewards and gold collection.
- Custom methods with integer return values.
- Descriptive Console messages for inspecting gameplay data.

### expected gameplay results.

| Statistic | Initial value | Final value |
| --- | ---: | ---: |
| Health | 100 | 75 |
| Stamina | 75 | 60 |
| Experience | 0 | 50 |
| Gold | 50 | 80 |

These results use the default character values and encounter amounts.

### debugging and testing.

During development, I corrected C# capitalization and syntax errors, an inconsistent method name, and an attempt to use a void method as a returned value. I also learned to check the Unity Console's message filters before assuming a script is not executing.

To demonstrate the lab, open the RPG statistics scene, select the Player GameObject, inspect its starting values and enter Play Mode. The Console displays the initial statistics and encounter results.

## technical skills demonstrated.

- C# data types, fields and arithmetic operators
- GameObjects, components and MonoBehaviour
- Start() and Update() lifecycle methods
- Transform, Vector3 and delta time
- Encapsulation and Unity field serialization
- Debugging using Debug.Log()
- Basic modular programming and return values
- Git commits and project organization

## limitations and next steps.

The vehicle initially moves automatically without player input. The RPG system simulates a predefined encounter rather than interactive combat and does not validate health or stamina limits.

The next milestone introduces keyboard controls, steering and parameterized gameplay methods.

## development screenshots
![alt text](image.png)