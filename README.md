# **Reverse1999 Assets**
![Header image](modules/dlc_share/singlebg/storybg/story_atcg/4_2/4_2_at_43.png)

An assets repository for [Reverse 1999](https://www.biligame.com/detail/?id=107530), focusing on cn version. Stars are welcomed.

Will update lastest stuff asap if i'm not lazy.


## Download assets
- For better download experience with git:
    + Use `--depth 1` to reduce size of commit history. 

        ```
        git clone --depth 1  https://github.com/myssal/Reverse-1999-CN-Asset.git
        ```
    + To download only a set of subfolders, use `sparse-checkout`    
        ```
        git clone --filter=blob:none --sparse --depth 1 https://github.com/myssal/Reverse-1999-CN-Asset.git
        cd Reverse-1999-CN-Asset
        git sparse-checkout set <subfolder 1> <subfolder 2>...
        ```
- Use some online tools to download certain subfolder as zip if you prefer.

## Useful subfolders   
| Content | Paths |
|---|---|
| L2D map | `mappings`|
| Arcanist l2d (cubism) | `live2d/roles` | 
| In-battle l2d | `roles` |
| Story cg, sprites l2d | `rolesstory` |
| Misc l2d | `roles_special`, `roles_bust` |
| UI content | `atlas` (deprecated), `atlassrc` |
| Story cg, bg | `modules/dlc_share/singlebg/storybg`, `singlebg/storybg` |
| Arcanist splash art | `singlebg/headicon_img` |
| Psychube | `singlebg/equipment` |
| Euphoria icon | `singlebg/characterdestiny/stone`|



