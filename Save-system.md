# Getting started

To make your object persistable, you need to do the following:

1. Make your monobehaviour inherit from `PersistableMonoBehaviour`, instead of `MonoBehaviour`
2. In the methods `OnStart` and `OnDestroy` of your own script call their base methods like so:     
```
void OnDestroy()
{
   base.OnDestroy();
}
```
3. Give the fields and properties you want to be persisted the `[SaveField]` attribute. It works on object references too, als long as they don't have reference loops.
4. If you have a prefab of your asset, clear the gameobject id of the prefab as shown below.
![afbeelding](https://user-images.githubusercontent.com/22636692/193803069-3c7baec6-6721-46f5-9ab2-6eddee916dea.png)
If you place an prefab in the scene manually, you need to use the same context menu to give the object an id.
5. Set the `PrefabPath` field of your prefab to it's own path, in accordance to the [Unity docs](https://docs.unity3d.com/ScriptReference/Resources.Load.html)
6. You can spawn the `SaveController` prefab to test (context menu buttons) or call the methods of the `SaveManager` singleton class.

You can find an example in the `Savetestscene`