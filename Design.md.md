# Design

All raw design assets can be found in the Assets/Prefabs/design-assets of the repo. The prefabs themselves can be found in Assets/Prefabs.

List of design assets: 

1. stadium.fbx
2. goal.obj
3. shooter.fbx
4. avatar.fbx
5. ball.obj
6. helmet.fbx
7. the associated materials and textures respectively for each of them 

3D assets were modelled using Blender 3.62. Each asset was modelled on a mid-poly range to allow a facet of realism while maintaining the lowest poly count possible. 


1. stadium.fbx

The stadium was designed seeking inspiration from the 2008 Beijing Olympic Games Olympic Green Field. It includes the playing field, spectator stands and seats, and other miscellaneous items.

2. goal.obj

The goalpost was sourced from an open source.

3. shooter.fbx

The shooter was modelled with reference to field hockey players - with a regular uniform tee and shorts, long socks, and a hockey stick. 

4. avatar.fbx

The avatar - also the goalie - was modelled with reference to the goalie and their necessary equipment - kickers, leg guards, blocker, foam hand protection, and hockey stick. To save on poly count the chest protector and goalie girdle were not included as the goalie wears a shirt and short over these equipment and subsequently do not become visible. 

The goalie and their equipment were intentionally designed to be a single mesh prefab for the mesh collider to work. 

5. ball.obj

The ball was sourced from an open source. 

6. helmet.fbx

The helmet was modelled with reference to the goalie's helmet. It will be parented to the avatar during gameplay. 

7. associated materials and textures respectively for each of them

The materials were designed in blender 3.6, baked into texture maps( diffuse, normal, roughness)and exported as materials.
