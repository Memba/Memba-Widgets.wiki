The installation of zombie via ```npm install zombie --save-dev``` will fail unless:

1. [Python 2.7.x](https://www.python.org/downloads/windows/) is installed;
2. Environment variable PYTHON is set to <installdir>/python.exe;
3. On Windows:

    * .NET framework 3.5 (including 2.0) is installed - via add/remove windows features in control panel (TBC)
    * [Microsoft Build Tools](http://www.microsoft.com/en-gb/download/details.aspx?id=40760) including VCBuild.exe are installed.

If .NET framework 2.0 is missing, the following message is displayed:  
*MSBUILD : error MSB4132: The tools version "2.0" is unrecognized. Available tools versions are "4.0".*

If VCBuild.exe is missing, the following message is displayed:  
*MSBUILD : error MSB3428: Could not load the Visual C++ component "VCBuild.exe". To fix this, 1) install the .NET Framework 2.0 SDK, 2) install Microsoft Visual Studio 2005 or 3) add the location of the component to the
 system path if it is installed elsewhere.  [C:\Users\Jacques-Louis\Documents\WebstormProjects\Kidoju\Kidoju.Widgets\node_modules\zombie\node_modules\jsdom\node_modules\contextify\build\binding.sln]*