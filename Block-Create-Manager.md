카메라의 앵글에 맞춰 일정한 간격으로 큐브가 생성되도록 한다.  

```
public class BlockCreateManager : MonoBehaviour
{
    [SerializeField] int blockCount = 10;
    [SerializeField] float gapX = 1.5f;
    [SerializeField] float initialY = 0.5f;
    [SerializeField] float gapZ = 1.0f;

    void Start()
    {
        for (int i = 0; i < blockCount; i++)
        {
            GameObject cube = GameObject.CreatePrimitive(PrimitiveType.Cube);

            if (i < blockCount / 2)
            {
                cube.transform.position = new Vector3(i * gapX, initialY, gapZ);
            }
            else
            {
                int temp = i % (blockCount / 2);

                cube.transform.position = new Vector3(temp * gapX, initialY, -gapZ);
            }
        }
    }
}
```

# start()
반복문을 이용해 원하는 개수(blockCount)만큼 생성한다.  

CreatePrimitive 함수를 이용하여 enum으로 설정된 3D 오브젝트 중 큐브를 생성한다.  

gapX와 gapY, 반복문 안의 i 변수를 활용하여 반복 횟수가 5 미만이면 카메라 화면안의 상단에 배치하고  

반복 횟수가 5 이상이면 카메라 화면안의 하단에 배치하도록 한다.  

![스크린샷(3)](https://github.com/user-attachments/assets/cba1f3b2-aa68-45d2-ac04-3345c189242b)
