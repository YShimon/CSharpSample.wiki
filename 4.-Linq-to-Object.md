
Linq(to Object)のサンプルコードを実装してます。  

Source File **[LinqToObjectSample.cs]**  
コードで利用しているデータは、[こちら](#sample-data)  

<h2>1. 要素の取得(単一) </h2> 

**ElementAtの動作**  

```
  Console.WriteLine("\nsampleData.ElementAtで取得した値を表示します 。");  
  Console.WriteLine($"sampleData.ElementAt(0).Idの値={sampleData001.ElementAt(0).Id}");  
  Console.WriteLine($"sampleData.ElementAt(1).Idの値={sampleData001.ElementAt(1).Id}");
```

プログラムを実行すると、下記のように表示されます。
````
sampleData.ElementAtで取得した値を表示します 。
sampleData.ElementAt(0).Idの値=1
sampleData.ElementAt(1).Idの値=3
````
  
  
**ElementAtOrDefaultの動作**

```
Console.WriteLine("\nsampleData.ElementAtOrDefaultで取得した値を表示します 。");
Console.WriteLine($"sampleData.ElementAtDefault(0).Idの値={sampleData001.ElementAtOrDefault(0).Id}");
Console.WriteLine($"sampleData.ElementAtDefault(1).Idの値={sampleData001.ElementAtOrDefault(1).Id}");
try
{
    Console.WriteLine($"sampleData.ElementAtDefault(6).Idの値={sampleData001.ElementAtOrDefault(6).Id}");
}
catch
{
    Console.WriteLine("sampleData.ElementAtOrDefault(6).Idは、NULLなので、Exceptionが発生します。");
    Console.WriteLine("Exeptionを回避するには、sampleData.ElementAtOrDefault(6)?.Idとします。");
    Console.WriteLine($"sampleData.ElementAtDefault(6).Idの値={sampleData001.ElementAtOrDefault(6)?.Id}");
}
```

プログラムを実行すると、下記のように表示されます。
````
sampleData.ElementAtOrDefaultで取得した値を表示します 。
sampleData.ElementAtDefault(0).Idの値=1
sampleData.ElementAtDefault(1).Idの値=3
sampleData.ElementAtOrDefault(6).Idは、NULLなので、Exceptionが発生します。
Exeptionを回避するには、sampleData.ElementAtOrDefault(6)?.Idとします。
sampleData.ElementAtDefault(6).Idの値=
````

   First  
   FirstOrDefault  
   Last  
   LastOrDefault  
   Single  
   SingleOrDefault  

<h2>2.要素の取得（複数）</h2>  

   Whereの動作(sampleDataのIdのリストを取得 SampleData001がnullでない要素のみを取得)  
   Distinct  
   Skip  
   SkipWhile  
   Take  
   TakeWhile  

<h2>3.集計</h2>
  
   Max  
   Min  
   Average  
   Sum  
   Count  
   Aggregate  

<h2>4.判定</h2>  
  
   All  
   Any  
   Contains  
   SequenceEqual  

<h2>5.集合</h2>  

   Union  
   Except  
   Intersect  

<h2>6.ソート</h2>  
  
   OrderBy  
   OrderByDescending  
   ThenBy  
   ThenByDescending  
   Reverse  

<h2>7.射影</h2>  

   Selectの動作(sampleDataのIdのリストを取得)  
   GroupBy  
   SelectMany  

<h2>8.結合</h2>  
  
   Create Sample Data  
   Join (Nullがあると結合できない)  
   GroupJoin  
   Concat  
   Zip  
   DefaultIfEmpty  

<h2>9.変換</h2>  
  
   OfType  
   Cast  
   ToArray  
   ToDictionary  
   ToList  
   ToLookup  
   AsEnumerable  

<h2 id="#sample-data">Sample Data</h2> 

Sample Collection[**sampleData001**]の内容  

|Index|Id?|LinkId|
|:--|:--|:--|
|0|1|10|
|1|3|10|
|2|2|10|  
|3|5|5|
|4|5|5|
|5|8|6|
|6|null|null|
|7|8|8|

データを生成しているコード
```
public class SampleData001 : BaseSampleData
{
    public int Id { get; set; }

    public int? LinkId { get; set; }

    var linkIds = new[]
    {
        new SampleData001()
        {
            Id = 1,
            LinkId = 10,
        },
        new SampleData001()
        {
            Id = 3,
            LinkId = 10,
        },
        new SampleData001()
        {
            Id = 2,
            LinkId = 10,
        },
        new SampleData001()
        {
            Id = 4,
            LinkId = 5,
        },
        new SampleData001()
        {
            Id = 5,
            LinkId = 5,
        },
        new SampleData001()
        {
            Id = 6,
        },
        null,
        new SampleData001()
        {
            Id = 8,
            LinkId = 8,
        },
    };
```
