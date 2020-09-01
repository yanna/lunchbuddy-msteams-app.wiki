By default Kudu (Azure continuous integration system) uses MsBuild 14.0 to compile the code. 
However this project needs MsBuild 16.0 so we need to manually update it to this. 
See: https://github.com/projectkudu/kudu/issues/2350

1. The build will fail and you will see in the logs it starts with: 
```
Command: "D:\home\site\deployments\tools\deploy.cmd"
Handling .NET Web Application deployment.
MSBuild auto-detection: using msbuild version '14.0.23107.0 built by: D14REL' from 'D:\Program Files (x86)\MSBuild\14.0\Bin'.
All packages listed in packages.config are already installed.
```
2. Go to your App Service > Deployment Tools\Advanced Tools (Left menu options) > Click Go link on the right
(todo insert pic)

3. Now you're in the Kudu environment. Click Debug Console > CMD on the top menu.
4. Navigate to D:\home\site\deployments\tools\deploy.cmd
(todo insert pic)

5. In the script, make the modifications in bold. 

<pre>
:: 1. Restore NuGet packages
IF /I "slnpath" NEQ "" (
  :: replace origin with
  call :ExecuteCmd nuget restore "%DEPLOYMENT_SOURCE%\slnpath" <b>-MSBuildPath "%MSBUILD_16_DIR%"</b>
  IF !ERRORLEVEL! NEQ 0 goto error
)

:: 2. Build to the temporary path
IF /I "%IN_PLACE_DEPLOYMENT%" NEQ "1" (
  :: replace origin with
  call :ExecuteCmd <b>"%MSBUILD_16_DIR%\MSBuild.exe"</b> "%DEPLOYMENT_SOURCE%\csprojpath" /nologo /verbosity:m /t:Build /t:pipelinePreDeployCopyAllFilesToOneFolder /p:_PackageTempDir="%DEPLOYMENT_TEMP%";AutoParameterizationWebConfigConnectionStrings=false;Configuration=Release;UseSharedCompilation=false /p:SolutionDir="%DEPLOYMENT_SOURCE%\solnpath\\" %SCM_BUILD_ARGS%
) ELSE (
  :: replace origin with
  call :ExecuteCmd <b>"%MSBUILD_16_DIR%\MSBuild.exe"</b> "%DEPLOYMENT_SOURCE%csprojpath" /nologo /verbosity:m /t:Build /p:AutoParameterizationWebConfigConnectionStrings=false;Configuration=Release;UseSharedCompilation=false /p:SolutionDir="%DEPLOYMENT_SOURCE%\solnpath\\" %SCM_BUILD_ARGS%
)
</pre>
6. Go to App Service > Deployment > Deployment Center. Click the Logs of the last failure and click Redeploy button.