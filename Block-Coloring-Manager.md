다섯 가지의 색을 배열에 미리 지정한 후 리스트에 넣어준 후 리스트를 무작위로 섞은 후 생성된 큐브 오브젝트에 색을 입힌다.  

```
public class BlockColoringManager : MonoBehaviour
{
    [SerializeField] List<Color> lists = new List<Color>();
    [SerializeField] Color[] colors;
    [SerializeField] int listCount = 10;

    public List<Color> Lists
    {
        get { return lists; }
    }

    public void FillColors()
    {
        colors = new Color[]
        {
            new Color(1, 0, 0),
            new Color(0, 1, 0),
            new Color(0, 0, 1),
            new Color(1, 1, 0),
            new Color(0, 1, 1)
        };
    }

    public void CreateColorList()
    {
        for (int i = 0; i < listCount; i++)
        {
            lists.Add(colors[i % (listCount / 2)]);
        }
    }

    public void Shuffle()
    {
        for (int i = lists.Count - 1; i > 0; i--)
        {
            int random = Random.Range(0, i);

            Color temp = lists[random];
            lists[random] = lists[i];
            lists[i] = temp;
        }
    }
}
```

## Modern Fisher-Yates shuffle 알고리즘
리스트를 무작위로 섞기 위해 사용된 알고리즘으로 초기 피셔-에이츠 셔플 알고리즘을 이용할 경우  

기존 리스트의 크기만큼의 새로운 리스트가 필요해 컴퓨터용으로 설계된 현대 피셔-에이츠 셔플 알고리즘을 사용한다.  

# 설명
n 개의 요소가 정렬되어 있을 경우  

1 부터 n 의 숫자 중 난수를 하나 정해 난수 순번의 요소와 n번째 요소를 바꿔치기 한다.  
  
1 부터 n-1의 숫자 중 난수 하나를 정해 난수 순번의 요소와 n-1번째 요소를 바꿔치기 한다.

위 과정을 1과 n-1의 값이 같아질 때까지 반복한다.

## 실행 결과
첫 번째 실행 시  

![스크린샷(4)](https://github.com/user-attachments/assets/fafc2eae-d7bd-4ceb-bf2a-b98abb6b1540)

두 번째 실행 시  

![스크린샷(5)](https://github.com/user-attachments/assets/f15514d8-4776-41a2-b72f-b2619df14850)
