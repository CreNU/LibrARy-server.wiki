+ Newtonsoft.Json을 에셋에 추가 후 `using Newtonsoft.Json.Linq;`
+ UnityWebRequest를 사용하기 위해 `using UnityEngine.Networking;`

```cs
using System.Collections;
using System.Collections.Generic;
using System.Text;
using UnityEngine;
using UnityEngine.Networking;

using Newtonsoft.Json;
using Newtonsoft.Json.Linq;


public class GetBookInfo : MonoBehaviour
{
    void Start()
    {
        Debug.Log("서버 요청중...");
        StartCoroutine(GetBookList("검색어"));
    }


    IEnumerator GetBookList(string BookTitle)
    {
        UnityWebRequest req = UnityWebRequest.Get("http://<server-ip>:<port>/<lib-name>?q=" + BookTitle);
        yield return req.SendWebRequest();

        if (req.isNetworkError || req.isHttpError) // 서버 요청 오류
        {
            Debug.Log(req.error);
            Debug.Log("서버에 연결할 수 없습니다 ㅠㅠ");
        }
        else // 쿼리 성공
        {
            string json = Encoding.Default.GetString(req.downloadHandler.data);
            JArray books = JArray.Parse(json);

            if (books.Count == 0)
            {
                Debug.Log("검색결과없음");
            }
            else
            {
                for (int i = 0; i < books.Count; i++)
                {
                    string title     = books[i]["title"].ToString();     // 제목
                    string author    = books[i]["author"].ToString();    // 저자
                    string publisher = books[i]["publisher"].ToString(); // 출판사
                    string symbol    = books[i]["symbol"].ToString();    // 십진분류법 기호
                    bool canBorrow   = (bool)books[i]["canBorrow"];      // 대출가능여부 (true=대출가능)
                    bool arAvailable = (bool)books[i]["arAvailable"];    // AR 사용가능여부
                    int floor, shelf, dir, col, row;                     // 책 위치 정보

                    Debug.Log(title);
                    Debug.Log(canBorrow);
                    
                    if (arAvailable) // AR 이용가능
                    {
                        floor = (int)books[i]["floor"];
                        shelf = (int)books[i]["shelf"];
                        dir = (int)books[i]["dir"];
                        col = (int)books[i]["col"];
                        row = (int)books[i]["row"];

                        Debug.Log("row= " + row + ", col= " + col + ", dir= " + dir);
                    }
                }
            }
        }
    }


    void Update()
    {
        //Debug.Log("test");
    }
}
```