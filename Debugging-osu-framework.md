I've set up our project to include `ppy/osu-framework` as a [git submodule](https://www.google.com/search?q=git%20submodule). A submodule is basically like a reference to another repository. With this reference, `ppy/osu-framework` essentially gets cloned within our S2VX project, and we can update it like any other git repository, e.g. pulling changes from `ppy/osu-framework` master.

When you initially clone S2VX, you may have an empty osu-framework folder inside of your S2VX root. You will need to tell git to specifically initialize and setup the submodule repository:

```bash
cd "C:\Users\Wax Chug da Gwad\Desktop\S2VX" # or wherever your S2VX project is cloned
git submodule update --init --recursive
```

Now, when you open up the `S2VX.sln`, you should see `osu.Framework` loaded in the Solution Explorer.

![image](https://user-images.githubusercontent.com/3955187/119444280-cee86e00-bcdf-11eb-9731-2317e2c01836.png)

Any breakpoints you set within the `osu.Framework` project should now be hit.