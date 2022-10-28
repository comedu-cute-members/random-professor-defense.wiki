# 🧸 public class SynergyProcessor
synergy 데이터(이름, 조건, 영향)를 csv 파일로부터 불러오고, 각각 쓰기 편하게 저장한다. 시너지를 계산하고 적용하는 역할도 한다.

## 📍class generator
synergy.csv와 synergyEffect.csv 파일을 읽고 세 개의 변수(private)에 나눠서 저장한다.
```C#
public SynergyProcessor()
    {
        List<Dictionary<string, string>> synergy_reader = CSVReader.ReadByString("synergy");
        synergyEffect = CSVReader.ReadByFloat("synergyEffect");

        // load synergy csv file
        for (int i = 0; i < SYNERGY_NUM; i++)
        {
            synergyNames[i] = synergy_reader[i]["synergy"]; // save synergy names
            string sSynergy = synergy_reader[i]["key"];
            List<int> nArraySynergy = sSynergy.Split(',').Select(Int32.Parse).ToList();

            synergyConditions.Add(nArraySynergy);
        }
    }
```
- `List<List<int>> synergyConditions` : 시너지 발동 조건 리스트(2차원)
- `Dictionary<int, string> synergyNames` : 시너지 이름 딕셔너리
- `List<Dictionary<string, float>> synergyEffect` : 시너지 효과 리스트(,딕셔너리)

usage:
```C#
SynergyProcessor synergyProcessor = new SynergyProcessor();
```

## 📍Constants
- `SYNERGY_NUM = 10`
- `SEONBAE_NUM = 29`

## 📍Get Functions
이 클래스의 private 변수를 읽고 싶을 때는 직접 접근할 수 없고 get 함수들을 통해 받을 수 있다. 
|function name|return type|description|variable|
|---|---|---|---|
|public GetSynergyCondition()|*List\<int\>*|한 개의 시너지의 조건들을 반환한다.|int synergyId|
|public GetSynergyName|string|한 개의 시너지의 이름을 반환한다.|int synergyId|

## 📍Public Functions
### `CallSynergy(int synergyId, int[] fieldSeonbae)`
