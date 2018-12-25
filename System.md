# システム
システムのためのページです
***
## 内容
* [開発環境](#Env)
* [データ入出力](#IO)
* [コード規則](#Codingrule)
* [ディレクトリ構成](#Dir)
* [クラスなど](#Classes)
    * [システム関係](#Classes_System)
        * [インターフェース](#Interfaces)
        * [SystemScript](#SystemScript)
        * [SystemVariables](#SystemVariables)
        * [JsonIO](#JsonIO)
    * [マップ関係](#Classes_Map)
        * [Field2D&lt;T&gt;](#Field2D&lt;T&gt;)
        * [MapCoordinate](#MapCoordinate)
        * [MapControllScript](#MapControllScript)
        * [MapBuildingScript](#MapBuildingScript)
        * [MapChipScript](#MapChipScript)
***
<details><summary><a id="Env">開発環境</a></summary><div>  

Unity 2018.2.20  
Visual Studio 2017  
.NET Framework 4.x系(C#6)  
</div></details>

***
<details><summary><a id="IO">データ入出力</a></summary><div>  

データ形式は通常.jsonで行い、入出力には.NET FrameworkのSystem.Runtime.Serialization.Jsonを用いて(実際はその中のDataContractJsonSerializerクラス)シリアライズ、デシリアライズを行います。Unity提供のシリアライザは通常使いません。どうしても使わなければならないような状況になったときはチーフに連絡してください。  
  
リファレンス  
[System.Runtime.Serialization.Json 名前空間](https://docs.microsoft.com/ja-jp/dotnet/api/system.runtime.serialization.json?view=netframework-4.7.2)  
[DataContractJsonSerializer クラス](https://docs.microsoft.com/ja-jp/dotnet/api/system.runtime.serialization.json.datacontractjsonserializer?view=netframework-4.7.2)
</div></details>

***
<details><summary><a id="Codingrule">コード規則</a></summary><div>  

基本的には[https://qiita.com/Ted-HM/items/67eddbe36b88bf2d441d](このサイト)を参考とします。  
上記サイトにない追加の規則は以下の通りとします。
* データ入出力などでIDisposableインターフェースを持つもの(入出力でSerializerを利用するときなど)はusingスコープを使う  
* 引数は可能であればpathでディレクトリ、nameで名前を表す。またこのとき、  
    * pathの最後には\は付けない  
    * nameの最後に拡張子は付けない  
    * @を用いた書き方にする  
例  
　C:  
　└DirA  
　　└DirB  
　　　└DirC  
　カレントディレクトリがC:でDirCにFILE.jsonを保存したいとすると  
　path = @"DirA/DirB/DirC"  
　name = FILE  
* コードに説明をコメントアウトで書く
* 上記の他クラスの目的などの軽い説明を&lt;summary&gt;タグで囲んで書く(マウスオーバーでタグの内容が見えます)  
</div></details>

***
<details><summary><a id="Dir">ディレクトリ構成</a></summary><div>  

ディレクトリ・ファイルの構成は以下の通りです。なおまだ具体的なマップ名や建物名が決まっていないため仮の名称です。  
 * ルートディレクトリ (=Application.dataPath)  
    * Temporary マップ移動時などのマップの一時的な保存  
        * Map1 マップ名[Map1]のデータの一時的な保存ディレクトリ  
            * Map1.json マップ名[Map1]のデータの一時的な保存ファイル  
            * ...  
        * Map2 マップ名[Map2]のデータの一時的な保存ディレクトリ  
        * ...  
     * Save セーブ用ディレクトリ  
        * Save1 セーブ名[Save1]のディレクトリ  
            * Map1 マップ名[Map1]のデータの保存ディレクトリ 
                * Map1.json マップ名[Map1]のデータの保存ファイル  
            * Map2 マップ名[Map2]のデータの保存ディレクトリ  
            * ...  
        * Save2 セーブ名[Save2]のディレクトリ  
        * ...  
    * Data データディレクトリ  
        * Building 建物やマップのデータディレクトリ  
            * Map1 Map1の建物やマップのデータディレクトリ  
                * Surface マップ地表のデータディレクトリ  
                    * Default.json デフォルトのマップ地表データ  
                    * Summer.json 夏用のマップ地表データ(例)  
                    * ...  
                * House1 家1のデータディレクトリ  
                    * Default.json デフォルトデータ  
                    * Underconstruction.json 建築中のデータ(例)  
                    * ...  
                * House2 家2のデータディレクトリ  
                    * Default.json デフォルトデータ  
                    * ...  
                * ...  
            * Map2 Map2の建物やマップのデータディレクトリ  
            * ...  
  
Default.jsonはその構造(マップの建物やマップ地表)の一番初めにロードするデータです。
</div></details>

***
## <a id="Classes">クラスなど</a>
### <a id="Classes_System">システム関係</a>
<details><summary><a id="Interfaces">インターフェース</a></summary><div> 

```
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

interface IJsonIO{//.json形式での入出力をサポートするものに付与するインターフェース. 実際にはJsonIO.JsonExport<T>とJsonIO.JsonImport<T>を使う
    bool JsonExport(string path,string name,bool overwrite);//pathディレクトリに[naem].jsonとして保存 成功すればtrue 失敗すればfalse
    bool JsonImport(string path,string name,bool overwrite);//pathディレクトリの[naem].jsonを読み込み,自分自身に適用 成功すればtrue 失敗すればfalse
}

interface IJsonSaveLoadable : IJsonIO{//.json形式でセーブ,ロードするものに付与するインターフェース.
    bool SaveAs(string savename,bool overwrite);//セーブ名をsavenameとしてデータを出力. overwriteで上書きの許可,不許可を制御. 成功すればtrue 失敗すればLogAssertionで警告を表示しfalse
    bool LoadFrom(string savename,bool overwrite);//セーブ名savenameからデータを入力. overwriteで上書きの許可,不許可を制御. 成功すればtrue データが存在しないなどで失敗すればLogAssertionで警告を表示しfalse
    bool SaveTemporary();//Temporaryにデータを出力.既に存在すれば上書き. 成功すればtrue 失敗すればLogAssertionで警告を表示しfalse
    bool LoadTemporary();//Temporaryからデータを入力. 成功すればtrue データが存在しないなどで失敗すればLogAssertionで警告を表示しfalse
}

interface IJsonSaveLoadInitializable : IJsonSaveLoadable{//初期にロードするデータ(Initial.json)を持っているものに付与するインターフェース.
    void Initialize(string name);//nameのInitial.jsonのロード
}

interface IVisibleObject{//見えるもの(マップチップなど)に付与するインターフェース.
    void Refresh();//自分の持つデータからSpriteやTransform等を設定する.
}
```
</div></details>

<details><summary><a id="SystemScript">SystemScript</a></summary><div>  
システム系を管理するスクリプトとして,何か(RootのオブジェクトやPlayerなど)に適用し、Awake時にSystemVariablesに代入する  

```
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class SystemScript : Monobehaviour
{
    public Sprite[] SpriteList;//スプライトのリスト
    
    void Awake();//Awake時にシステム関係(アイテム情報やマップチップ情報など)をロードして,SystemVariable.Initialize(this)で適用する.

    public SaveAs(string savename);//savenameディレクトリに(なければ作成)データを保存する.

    public SaveTemporary(string savename);//Temporaryディレクトリにデータを保存(既に存在する場合上書き)する.
}
```
</div></details>

<details><summary><a id="SystemVariables">SystemVariables</a></summary><div> 
システム的な変数を管理する。実際はSystemScriptから代入される。  

```
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public static class SystemVariables//システム関係の変数を司る静的クラス.
{
    public string RootPath{get;private set};//ディレクトリ構成を参照
    Sprite[] SpriteList;//スプライトのリスト

    public void CopiedFrom(SystemScript scr);//scrをコピー
}
```
</div></details>

<details><summary><a id="JsonIO">JsonIO</a></summary><div>  
.json形式での入出力を司る。  

```
using System;
using System.Collections;
using System.Collections.Generic;
using System.Runtime.Serialization.Json;

public static class JsonIO
{
    public bool JsonExport<T>(T obj, string path,string name);//objをpathディレクトリに[naem].jsonとして保存 成功すればtrue 失敗すればfalse
    public T JsonImport<T>(string path,string name);//pathディレクトリの[naem].jsonを読み込む 失敗などで読み込めなければ,LogAssertionで警告を表示しdefault(T)を返す
}
```
</div></details>

### <a id="Classes_Map">マップ関係</a>
<details><summary><a id="Field2D&lt;T&gt;">Field2D&lt;T&gt;</a></summary><div>  
単純な2次元フィールド。  

```
using System;
public class Field2D<T>//単純な2次元フィールド
{
    [DataMember]
    public int X{get;set;}//第1インデクサーのサイズ. set時にはfieldを拡大,縮小(縮小の場合はDebug.Logでの表示)すること.

    [DataMember]
    public int Y{get;set;}//第2インデクサーのサイズ. set時にはfieldを拡大,縮小(縮小の場合はDebug.Logでの表示)すること.

    [DataMember]
    public T[][] field;//実際に値が格納されるフィールド.
    
    //コンストラクタ. 
    public Field2D();
    public Field2D(int x,int y);//X,Y,fieldをサイズを適用し初期化すること.
}
```
</div></details>

<details><summary><a id="MapCoordinate">MapCoordinate</a></summary><div>  
マップ上での座標と実際のUnity上での座標を変換する。  

```
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

[DataContract]
public class MapCoordinate{
    [DataMember]
    public int X;
    [DataMember]
    public int Y;

    public Vector2 ToVector2(){//Vector2に変換
        return new Vector2(
            (-x + y)/ 2f / SystemVariable.CHIP_WIDTH,
            ( x + y)/ 2f / SystemVariable.CHIP_HEIGHT
        );
    }
    public float Depth(){//マップチップの標準的な深さに変換
        return x + y;
    }
}
```
</div></details>

<details><summary><a id="MapControllScript">MapControllScript</a></summary><div>  
マップを包括的に管理するクラス。マップ移動やデータロードに応じてMapBuildingScriptを組み立てる。  

```
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

[DataContract]  
public class MapControllScript : IJsonSaveLoadable : IVisibleObject{  
    [DataMember]  
    public string MapName{get;private set;}//マップ名  

    [DataMember]
    public MapBuildingScript MapSurface;//地表を取り扱うMapObject. 他のあらゆるMapObjectよりも奥で描写する.

    [DataMember]
    public Dictionary<string,MapBuildingScript> Buildings;//キー: 建物名, 値: 対応するMapObjectとする.

    //IJsonSaveLoadInitializable
    public void Initialize(string mapname); //マップ名を引数にとり,対応するディレクトリからInitial.jsonを読み込み,Map,Buildingsに適用する.またMapNameも変える.
    public bool JsonExport(string path,string name);//再帰的に適用する必要はない.
    public bool JsonImport(string path,string name);//再帰的に適用する必要はない.
    public bool SaveAs(string savename);//再帰的に適用する必要はない.
    public bool LoadFrom(string savename);//再帰的に適用する必要はない.
    public bool SaveTemporary();//再帰的に適用する必要はない.
    public bool LoadTemporary();//再帰的に適用する必要はない.

    //IVisibleObject
    public void Refresh();//メンバもRefresh()を持っていれば再帰的に適用する.
}
```
</div></details>

<details><summary><a id="MapBuildingScript">MapBuildingScript</a></summary><div> 
MapControllScriptからの要請に応じて、建物単位でのデータ読み込み等の管理をする。  

```
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

[DataContract]
public class MapBuildingScript : IJsonSaveLoadable : IVisibleObjec : MonoBehaviour{
    [IgnoreDataMember]
    public static GameObject ChipPrefab; //マップチップのプレハブ

    [IgnoreDataMember]
    public MapControllScript Parent{get;set;}//このスクリプトを管理するMapController

    [DataMember]
    public MapCoordinate Origin;//マップ座標系での基準点.MapController の MapSurface に充てられている場合は(X,Y)=(0,0)とすること.

    [DataMember]
    public string BuildingName;//建物などの名前(House1など)

    [DataMember]
    public string Status;//建物の状況名(InitialやUnderconstructionなど)
        
    [DataMember]
    public Field2D<MapChipScript> ChipField;//マップチップの管理

    //IJsonSaveLoadable
    public void Initialize(string buildingname); //建物名を引数にとり,対応するディレクトリからInitial.jsonを読み込み,Status,ChipFieldに適用する.またbuildingnameも変える.
    public bool JsonExport(string path,string name);//再帰的に適用する必要はない.
    public bool JsonImport(string path,string name);//再帰的に適用する必要はない.
    public bool SaveAs(string savename);//再帰的に適用する必要はない.
    public bool LoadFrom(string savename);//再帰的に適用する必要はない.
    public bool SaveTemporary();//再帰的に適用する必要はない.
    public bool LoadTemporary();//再帰的に適用する必要はない.

    //IVisibleObject
    public void Refresh();//メンバもRefresh()を持っていれば再帰的に適用する.
}
```
</div></details>

<details><summary><a id="MapChipScript">MapChipScript</a></summary><div> 
MapBuildingScriptからの要請に応じて、実際にSpriteや当たり判定を司る。  

```
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

[DataContract]
public class MapChipScript : IJsonSaveLoadable : IVisibleObject : MonoBehaviour{

    public static const int CHIP_WIDTH = ;//マップチップの横の大きさ
    public static const int CHIP_HEIGHT = ;//マップチップの縦の大きさ

    [IgnoreDataMember]
    public MapBuildingScript Parent{get;set;}//このスクリプトを管理するMapObjectScript
    
    [DataMember]
    public int SpriteID{get;set;}//適用するスプライトのID
    
    [DataMember]
    public bool Collision{get;set;}//衝突判定
    
    [DataMember]
    public MapCoordinate Coordinate{get;set;}//MapCoordinateでの座標

    //IJsonSaveLoadable
    public bool JsonExport(string path,string name);//再帰的に適用する必要はない.
    public bool JsonImport(string path,string name);//再帰的に適用する必要はない.
    public bool SaveAs(string savename);//再帰的に適用する必要はない.
    public bool LoadFrom(string savename);//再帰的に適用する必要はない.
    public bool SaveTemporary();//再帰的に適用する必要はない.
    public bool LoadTemporary();//再帰的に適用する必要はない.

    //IVisibleObject
    public void Refresh();//メンバもRefresh()を持っていれば再帰的に適用する.
}
```
</div></details>
