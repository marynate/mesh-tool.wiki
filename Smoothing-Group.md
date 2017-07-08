![image](https://user-images.githubusercontent.com/3735467/27982921-0f829bf2-63e3-11e7-9d30-e5726426ecca.png)

In Unreal Engine, each Static Mesh face has a SmoothingMask flag, which can has value from 0 - 31.
SmoothingMask value 0 means faces will have facet shading.
2 faces have same SmoothingMask index will have smooth shading except the SmoothingMask value is 0.

To display smoothing group of faces, select faces first, check "**Display Selected Face Info**" on in **Display** category:

![image](https://user-images.githubusercontent.com/3735467/27982917-e7d11796-63e2-11e7-9651-46686b6ba46c.png)

Now you can see Face Index, Smoothing Group and Material Index of selected faces.

![image](https://user-images.githubusercontent.com/3735467/27982923-20649e84-63e3-11e7-856b-0374890f60f4.png)

You can use "Assign Smoothing Group" button in "Face" category to assign different smoothing group to selected faces:

![image](https://user-images.githubusercontent.com/3735467/27982938-530c6876-63e3-11e7-9230-8814f7cab305.png)

![image](https://user-images.githubusercontent.com/3735467/27982929-47bcdce4-63e3-11e7-917a-330d5152944d.png)

Here you can see same cube assigned each faces to SmoothingMask 1.

![image](https://user-images.githubusercontent.com/3735467/27982940-7a6dff10-63e3-11e7-85ba-e1a0906a089f.png)


