Upgrade Powershell to latest stable version first ->
run powershell as admin and execute this command to update powershell.
winget install --id Microsoft.PowerShell --source winget --force

then verify version if it is latest or not with this command.
$Host


IMPORTANT NOTE :- use Powershell 7 from start menu by searching it after update to make direnv work correctly.

------------------------------------------------------------------------------------------------------

direnv ->
https://github.com/direnv/direnv/releases

download file direnv.windows-amd64 (it is executable file without .exe extension)
https://github.com/direnv/direnv/releases/download/v2.37.1/direnv.windows-amd64

------------------------------------------------------------------------------------------------------

just ->
https://github.com/casey/just/releases

download just x86_64-pc-windows-msvc.zip
https://github.com/casey/just/releases/download/1.45.0/just-1.45.0-x86_64-pc-windows-msvc.zip

------------------------------------------------------------------------------------------------------

setup tools directory ->
create tools dir in C drive and create sub dirs direnv and just in it.
rename direnv.windows-amd64 file to direnv.exe and put it inside tools/direnv dir.
extract just zip data and put it into tools/just dir.

------------------------------------------------------------------------------------------------------

verify tools working or not ->
open powershell and execute two commands

direnv version
it will print direnv verison

just --version
it will print just verison

------------------------------------------------------------------------------------------------------

setup system environment variables ->
add both paths to system environment variables C:\tools\direnv and C:\tools\just in 'path' variables.

------------------------------------------------------------------------------------------------------

Hook Direnv into PowerShell ->

check if profile is exists or not 
$PROFILE

it will print path of profile
C:\Users\Admin\Documents\PowerShell\Microsoft.PowerShell_profile.ps1

check status of profile is valid or not - this will print true or false
Test-Path $PROFILE

if the test is 'false' and file doesn't exists on that locaiton then create new profile
execute this to create new profile

if (!(Test-Path -Path $PROFILE)) {
    New-Item -ItemType File -Path $PROFILE -Force
}

it will print something like this with profile directory.

			Directory: C:\Users\Admin\Documents\PowerShell

		Mode                 LastWriteTime         Length Name
		----                 -------------         ------ ----
		-a----        24-12-2025     02:05              0 Microsoft.PowerShell_profile.ps1


double check if profile has valid path just type and hit enter it should print 'true'
Test-Path $PROFILE

then just simply type $PROFILE and hit enter it will print profile path
C:\Users\Admin\Documents\PowerShell\Microsoft.PowerShell_profile.ps1

type notepad $PROFILE to open profile in notepad and add this line at the bottom of file and save it.
Invoke-Expression "$(direnv hook pwsh)"


allow powershell to use profile correctly ->
execute this command and type 'A' for Yes to All and hit enter.
Set-ExecutionPolicy RemoteSigned

		Execution Policy Change
		The execution policy helps protect you from scripts that you do not trust. Changing the execution policy might expose
		you to the security risks described in the about_Execution_Policies help topic at
		https:/go.microsoft.com/fwlink/?LinkID=135170. Do you want to change the execution policy?
		[Y] Yes  [A] Yes to All  [N] No  [L] No to All  [S] Suspend  [?] Help (default is "N"): A
	

------------------------------------------------------------------------------------------------------

setup system environment variables for direnv cache directories ->

create directories app data dir
mkdir c:\tools\direnv\conf
mkdir c:\tools\direnv\cache
mkdir c:\tools\direnv\data

add these variables in system environment variables
DIRENV_CONFIG: c:\tools\direnv\conf
XDG_CACHE_HOME: c:\tools\direnv\cache
XDG_DATA_HOME: c:\tools\direnv\data

------------------------------------------------------------------------------------------------------

install git in windows and add git bin path to system environment variables ->
this will enable linux style bash terminal for direnv to read .envrc files.
add git path C:\Program Files\Git\bin to path variable in system environment variables

------------------------------------------------------------------------------------------------------

create sample project to verify if direnv is working or not ->
create dir 'envrc-test'
create blank .envrc file in this dir
edit file and add export API_KEY="MY-API-KEY-ABCD-1234"

now open new poweshell 7 and goto sample project with 'cd' command like cd C:\Users\Admin\Desktop\envrc-test

and hit the command direnv allow.

then again hit the command cd C:\Users\Admin\Desktop\envrc-test

it will print something like this -
←[0mdirenv: loading ~/Desktop/envrc-test/.envrc
←[0mdirenv: export +API_KEY +COMMONPROGRAMFILES +COMSPEC +EXEPATH +HOME +MSYSTEM +PATH +PLINK_PROTOCOL 
+PROGRAMFILES +SYSTEMDRIVE +SYSTEMROOT +TERM +WINDIR -ComSpec -CommonProgramFiles -Path -ProgramFiles 
-SystemDrive -SystemRoot -windir

make sure API_KEY is also exported then hit $env:API_KEY to verify is variable is successfully exported or not.
this will print -
MY-API-KEY-ABCD-1234

------------------------------------------------ END OF DOCUMENT ------------------------------------------------