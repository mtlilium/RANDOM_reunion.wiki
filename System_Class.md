# システム_クラス
クラスやインターフェースなどの情報を管理するページです。
***
* [インターフェース](#Interface)
    * [インターフェース](#)
* [システム関係](#Classes_System)
    * [SystemScript](#SystemScript)
    * [SystemVariables](#SystemVariables)
    * [JsonIO](#JsonIO)
    * [Field2D&lt;T&gt;](#Field2D&lt;T&gt;)
* [マップ関係](#Classes_Map)
    * [MapCoordinate](#MapCoordinate)
    * [MapControllScript](#MapControllScript)
    * [MapBuildingScript](#MapBuildingScript)
    * [MapChipScript](#MapChipScript)
***
## <a id="Interface">インターフェース</a>
<details><summary><a id="IJsonIO">IJsonIO</a></summary><div>  

json形式での入出力をサポートするものに付与するインターフェース。  
実際にはJsonIO.JsonExport<T>とJsonIO.JsonImport<T>を使う。
</div></details>

<details><summary><a id="IJsonSavable">IJsonSavable</a></summary><div>  

json形式でセーブするものに付与するインターフェース。  
継承: IJsonIO
</div></details>

<details><summary><a id="IJsonLoadable">IJsonLoadable</a></summary><div>  

json形式でロードするものに付与するインターフェース。  
継承: IJsonIO
</div></details>

<details><summary><a id="IJsonSaveLoadable">IJsonSaveLoadable</a></summary><div>  

json形式でセーブ,ロードするものに付与するインターフェース。  
継承: IJsonSavable, IJsonLoadable  
</div></details>

<details><summary><a id="IJsonTemporarySavable">IJsonTemporarySavable</a></summary><div>  

json形式で一時的にセーブするものに付与するインターフェース。  
継承: IJsonIO  
</div></details>

<details><summary><a id="IJsonTemporaryLoadable">IJsonTemporaryLoadable</a></summary><div>  

json形式で一時的にロードするものに付与するインターフェース。  
継承: IJsonIO  
</div></details>

<details><summary><a id="IJsonTemporarySaveLoadable">IJsonTemporarySaveLoadable</a></summary><div>  

json形式で一時的にセーブ,ロードするものに付与するインターフェース。  
継承: IJsonTemporarySavable, IJsonTemporaryLoadable  
</div></details>

<details><summary><a id="IJsonInitializable">IJsonInitializable</a></summary><div>  

初期にロードするデータ(Initial.json)を持っているものに付与するインターフェース。  
継承: IJsonIO  
</div></details>

<details><summary><a id="IVisibleObject">IVisibleObject</a></summary><div>  

見えるもの(マップチップなど)に付与するインターフェース。
</div></details>

## <a id="Classes_System">システム関係</a>

<details><summary><a id="SystemScript">SystemScript</a></summary><div>  
システム系を管理するスクリプトとして,何か(RootのオブジェクトやPlayerなど)に適用し、Awake時にSystemVariablesに代入する  
</div></details>

<details><summary><a id="SystemVariables">SystemVariables</a></summary><div> 
システム的な変数を管理する。実際はSystemScriptから代入される。  
</div></details>

<details><summary><a id="JsonIO">JsonIO</a></summary><div>  
json形式での入出力を管理する。  
</div></details>

<details><summary><a id="Field2D&lt;T&gt;">Field2D&lt;T&gt;</a></summary><div>  
単純な2次元配列。  
</div></details>

## <a id="Classes_Map">マップ関係</a>
<details><summary><a id="MapCoordinate">MapCoordinate</a></summary><div>  
マップ上での座標と実際のUnity上での座標を変換する。  
</div></details>

<details><summary><a id="MapControllScript">MapControllScript</a></summary><div>  
マップを包括的に管理するクラス。マップ移動やデータロードに応じてMapBuildingScriptを組み立てる。  
</div></details>

<details><summary><a id="MapBuildingScript">MapBuildingScript</a></summary><div> 
MapControllScriptからの要請に応じて、建物単位でのデータ読み込み等の管理をする。  
</div></details>

<details><summary><a id="MapChipScript">MapChipScript</a></summary><div> 
MapBuildingScriptからの要請に応じて、実際にSpriteや当たり判定を司る。  
</div></details>
