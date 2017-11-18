# [Support function](https://github.com/toolbuddy/docoGen/tree/master/test) of docoGen
Click the link to see latest support!

# Step by step 
1. Install [`node.js`](https://nodejs.org/en/)

![](https://i.imgur.com/ffw3T0O.png)

2. Using `npm` to get the package

![](https://i.imgur.com/UXCn3Qe.png)

3. After installation, if you first time to use docoGen, you can use the script to install our dependencies.
    * Under the directory which just `npm install` to get docoGen in previous step, run:
    * For `Linux` users: `bash node_modules/docogen/install_dep.sh`
    * For `Window` users: `.\node_modules\docogen\install_dep.bat`
> It will take several minutes to download dependencies (Both `Linux`, `Window` platform)
> When download process has been done, the installation window will pop up (For `Window` user)

4. After you get all dependencies, now it's time to play!
    * Write down the script in `.docogen` with **JSON** format
    > New feature!
    > Also, you can edit markdown script instead using `.docogen`.
    > Cheer!
    >
    ![](https://i.imgur.com/SuGF4yt.png)
    * Overview
    ![](https://i.imgur.com/3dNpV67.png)

5. When all docogen script has been added, we can generate LaTeX pdf now!
    * Write the js file named `latex_method.js` (you can see more in [`test/`](https://github.com/toolbuddy/docoGen/tree/master/test)) 
    ![](https://i.imgur.com/nUwJwj6.png)
    * And run the command `node <your.js>`
    ![](https://i.imgur.com/KdlFtKC.png)
    * If you see this, it means generating process has been done!
    ![](https://i.imgur.com/ZPYuCed.png)

6. Check the result!
![](https://i.imgur.com/9FWGCA9.png)
![](https://i.imgur.com/YzFBkOO.png)



