
## Linq(to Object)のサンプル  

Source Fileはこちら→  **[Linq/Program.cs](https://github.com/YShimon/CSharpSample/blob/master/Linq/Program.cs)**  
  

<h2>1. 要素の取得(単一) </h2> 

***拡張メソッド:ElementAt***  
機能:コレクションにインデックスを指定して値を取得する
```
/// <summary>
/// 要素の取得（単一） 
/// ElementAtのサンプル
/// </summary>
private static void ElementAt()
{
    // コレクションsaampleDataからインデックスを指定して値を取得する
    // インデックスが範囲外の場合は、例外発生（例外を発生させたくない場合は、ElementAtOrDefaultを利用する）
    var elementAt0 = sampleData001.ElementAt(0).Id;
    var elementAt1 = sampleData001.ElementAt(1).Id;

    // 取り扱いデータを表示します
    ShowSample001();

    // 結果を表示します
    Console.WriteLine("------------------------------");
    Console.WriteLine("Enumerable.ElementAtのサンプルです");
    Console.WriteLine("------------------------------");
    Console.WriteLine($"\tsampleData.ElementAt(0).Id = {elementAt0}");
    Console.WriteLine($"\tsampleData.ElementAt(1)    = {elementAt1}");
    Console.WriteLine($"{Environment.NewLine}");
    Console.WriteLine("インデックスが範囲外(sampleData001.ElementAt(10))の値を取得しようとすると、例外が発生します");
    Console.WriteLine($"{Environment.NewLine}");

    // 配列が範囲外のため、例外が発生します
    // ちなみに、_(アンダーバー)は廃棄を意味しています
    _ = sampleData001.ElementAt(10);
}
```  

<br>
<br>  
    
***拡張メソッド:ElementAtOrDefault***  
機能:コレクションにインデックスを指定して値を取得する(インデックスが範囲外の場合は、規定値(null)を戻す)
```
/// <summary>
/// 要素の取得（単一） ElementAtOrDefaultのサンプル
/// </summary>
private static void ElementAtOrDefault()
{
    // コレクションsaampleDataからインデックスを指定して値を取得する
    // インデックスが範囲外の場合は、規定値を戻す
    var elementAtOrDefault00 = sampleData001.ElementAtOrDefault(0).Id;
    var elementAtOrDefault01 = sampleData001.ElementAtOrDefault(1);
    var elementAtOrDefault10 = sampleData001.ElementAtOrDefault(10);

    // 取り扱いデータを表示します
    ShowSample001();

    // 結果を表示します
    Console.WriteLine("------------------------------");
    Console.WriteLine("Enumerable.ElementAtOrDefaultのサンプルです");
    Console.WriteLine("------------------------------");
    Console.WriteLine($"\tsampleData.ElementAtOrDefault(0).Id = {elementAtOrDefault00}");
    Console.WriteLine($"\tsampleData.ElementAtOrDefault(1)    = {elementAtOrDefault01}");
    Console.WriteLine($"{Environment.NewLine}");
    Console.WriteLine("インデックスが範囲外(sampleData001.ElementAtOrDefault(10))の値を取得しようとすると、Nullが取得されます");
    Console.WriteLine($"{Environment.NewLine}");
    Console.WriteLine($"\tsampleData.ElementAtOrDefault(10)   = {elementAtOrDefault10}");
    Console.WriteLine($"{Environment.NewLine}");
}
```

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

