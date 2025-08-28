### Create a PAT, with a least `read:packages` scope.
1. Go to Settings -> Developer Settings -> Personal Access Tokens (classic) -> Generate New Token
2. Select **at least** `read:packages`.

<img width="798" height="716" alt="image" src="https://github.com/user-attachments/assets/4ee834ef-9c8e-4a50-a35d-6426f702cbfe" />

3. Copy your token.
4. Open (or create) `settings.xml` in your `.m2` folder, which is located at `C:\Users\USER\.m2`.
5. Add a `server` under `servers`, replacing `USERNAME` with your GitHub username (case-sensitive) and `TOKEN` with your generated token.

```xml
<servers>
    <server>
        <id>github</id>
        <username>USERNAME</username>
        <password>TOKEN</password>
    </server>
</servers>
```

6. Done!