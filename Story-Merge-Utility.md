1. Copy the S2RY files you want to merge into the StoryMerge directory, e.g. input1.s2ry and  input2.s2ry.

![image](https://user-images.githubusercontent.com/3955187/119212277-21b9ef80-ba6c-11eb-9e9a-1350975943ac.png)

2. Navigate to the StoryMerge directory via command line.

```bash
cd StoryMerge
```

3. Rebuild the project.

```bash
dotnet build
```

3. Use dotnet run to execute the CLI tool.

```bash
dotnet run -i input1.s2ry input2.s2ry -o output.s2ry
```