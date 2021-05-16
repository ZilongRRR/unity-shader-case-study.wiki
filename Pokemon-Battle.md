## NOTE
### MonoBehaviour.OnRenderImage(RenderTexture,RenderTexture)
> Unity calls after a Camera has finished rendering, that allows you to modify the Camera's final image.

### Graphics.Blit
> Copies source texture into destination render texture with a shader.

> This is mostly used for implementing post-processing effects.

### Screen Transition
* Cutoff

### UNITY_UV_STARTS_AT_TOP
> 判斷螢幕座標原點是在左上還是右上，不同平台可能會造成效果是顛倒


#### REF
* [Unity Documentation | Graphics.Blit](https://docs.unity3d.com/ScriptReference/Graphics.Blit.html)
* [Shaders Case Study - Pokémon Battle Transitions](https://www.youtube.com/watch?v=LnAoD7hgDxw&ab_channel=Makin%27StuffLookGood)
* [Unity Shader入门（一）——宝可梦战斗切屏特效](https://www.codenong.com/cs106862401/)