## <a id="Classes">クラスなど</a>
### <a id="Classes_System">システム関係</a>
<details><summary><a id="Interfaces">インターフェース</a></summary><div> 

</div></details>

<details><summary><a id="SystemScript">SystemScript</a></summary><div>  
システム系を管理するスクリプトとして,何か(RootのオブジェクトやPlayerなど)に適用し、Awake時にSystemVariablesに代入する  
</div></details>

<details><summary><a id="SystemVariables">SystemVariables</a></summary><div> 
システム的な変数を管理する。実際はSystemScriptから代入される。  
</div></details>

<details><summary><a id="JsonIO">JsonIO</a></summary><div>  
json形式での入出力を司る。  
</div></details>

### <a id="Classes_Map">マップ関係</a>
<details><summary><a id="Field2D&lt;T&gt;">Field2D&lt;T&gt;</a></summary><div>  
単純な2次元フィールド。  
</div></details>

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
