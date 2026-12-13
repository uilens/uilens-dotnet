# UILens .NET

UILens for Windows: a catalog and workbench for inspecting existing .NET UI components, editing preview properties, and running component tests. This is independent of UILens KMP and UILens Swift.

This bootstrap contains a platform-independent .NET 10 project and the implementation brief. It does not yet contain a Windows app.

- [Agent implementation brief](AGENT-PROMPT.md)
- [Windows Figma references](design/README.md)

```sh
dotnet build UILens.slnx
```

This validates only the starter on a machine with the .NET 10 SDK. Windows UI, DPI, accessibility and test-runner integration require verification on Windows.
