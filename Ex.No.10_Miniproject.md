# Ex.No: 10  Implementation of 2D/3D game runner
### DATE:07.12.2026                                                                            
### REGISTER NUMBER : 212223240095
### AIM: 
To develop a game runner in Unity 
### Algorithm:
```
1. Create the ground and obstacle environment.
2. Add the NavMeshSurface component.
3. Bake the navigation mesh.
4. Add NavMeshAgent to the AI character.
5. Assign the target destination.
6. Calculate the path using SetDestination().
7. Avoid obstacles during movement.
8. Display the success message when the target is reached.

```  
### Program:
AIPathfinder.cs

```

using UnityEngine;
using UnityEngine.AI;

public class AIPathfinder : MonoBehaviour
{
    public Transform target;

    private NavMeshAgent agent;
    private bool reachedTarget = false;

    void Start()
    {
        agent = GetComponent<NavMeshAgent>();

        agent.speed = 3.5f;
        agent.angularSpeed = 120f;
        agent.acceleration = 8f;
        agent.stoppingDistance = 0.5f;

        if (target != null)
        {
            agent.SetDestination(target.position);
        }
    }

    void Update()
    {
        if (target == null || agent == null)
            return;

        if (!agent.pathPending &&
            agent.hasPath &&
            agent.remainingDistance <= agent.stoppingDistance + 0.2f)
        {
            if (!reachedTarget)
            {
                reachedTarget = true;
                Debug.Log("Target Reached Successfully!");
            }
        }
    }

    void OnGUI()
    {
        GUIStyle style = new GUIStyle();
        style.fontSize = 25;
        style.normal.textColor = Color.green;

        GUI.Label(
            new Rect(20, 20, 500, 50),
            reachedTarget ? "TARGET REACHED!" : "AI FINDING PATH...",
            style
        );
    }
}


```
MovingObstacle.cs
```

using UnityEngine;

public class MovingObstacle : MonoBehaviour
{
    public float speed = 1.5f;
    public float distance = 4f;

    private Vector3 startPosition;

    void Start()
    {
        startPosition = transform.position;
    }

    void Update()
    {
        float movement =
            Mathf.PingPong(Time.time * speed, distance);

        transform.position =
            startPosition + Vector3.right * movement;
    }
}
```
TargetRotation.cs
```

using UnityEngine;

public class TargetRotation : MonoBehaviour
{
    void Update()
    {
        transform.Rotate(0, 60 * Time.deltaTime, 0);
    }
}
```






### Output:
<img width="1717" height="698" alt="Screenshot 2026-12-08 163440" src="https://github.com/user-attachments/assets/2136ad12-0a3c-45c7-a5ad-c51f81a33b25" />

### Result:
Thus the game was developed using Unity and adopted _-----------AI technology.
