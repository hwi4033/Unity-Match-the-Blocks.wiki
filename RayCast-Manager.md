마우스 클릭으로 광선을 쏴 큐브의 색을 저장하고 같은 색의 큐브를 연속으로 클릭 시 큐브 오브젝트를 파괴한다.  

```
public class RayCastManager : MonoBehaviour
{
    [SerializeField] GameObject firstCube = null;

    private void Update()
    {
        OnClick();
    }

    public void OnClick()
    {
        if (Input.GetMouseButtonDown(0))
        {
            Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
            RaycastHit hit;

            if (Physics.Raycast(ray, out hit))
            {
                GameObject clickedCube = hit.collider.gameObject;

                if (firstCube == null)
                {
                    firstCube = clickedCube;
                }
                else
                {
                    if (firstCube != clickedCube)
                    {
                        Color firstColor = firstCube.GetComponent<Renderer>().material.color;
                        Color secondColor = clickedCube.GetComponent<Renderer>().material.color;

                        if (firstColor == secondColor)
                        {
                            Destroy(firstCube);
                            Destroy(clickedCube);
                        }

                        firstCube = null;
                    }
                }
            }
        }
    }
}
```