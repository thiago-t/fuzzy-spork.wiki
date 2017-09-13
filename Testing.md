# **Install Java**

Open Windows PowerShell and type:

     java -version

If the message is similar to:

    java version "1.8.0_144"
    Java(TM) SE Runtime Environment (build 1.8.0_144-b01)
    Java HotSpot(TM) 64-Bit Server VM (build 25.144-b01, mixed mode)

Go to the next step. If java isn't installed, abort this testing right now!
***
# **Get latest release**

To get the latest release, click on the link below:

   [Releases](https://github.com/thiago-t/fuzzy-spork/releases)

and download the latest release.
***
# **Run**

Type the code below in PowerShell.

    java -cp sum-<RELEASE NUMBER>-SNAPSHOT.jar s2b.tst.sum.App
***
# **Input test cases**

~> **Test Case 01**

| Action | Expected |
| ---      | ---       |
|Type '0' in field A| A = 0          |
|Type '0' in field B| B = 0          |
| `run`|SUM = 0|

~> **Test Case 02**

| Action | Expected |
| ---      | ---       |
|Type '1' in field A| A = 1          |
|Type '0' in field B| B = 0          |
| `run`|SUM = 1|

~> **Test Case 03**

| Action | Expected |
| ---      | ---       |
|Type '0.5' in field A| A = 0.5          |
|Type '0.5' in field B| B = 0.5          |
| `run`|SUM = 1|

~> **Test Case 04**

| Action | Expected |
| ---      | ---       |
|Type '-10' in field A| A = -10        |
|Type '0' in field B| B = 0         |
| `run`| ERROR |

~> **Test Case 05**

| Action | Expected |
| ---      | ---       |
|Type '0' in field A| A = 0        |
|Type '-10' in field B| B = -10        |
| `run`| ERROR |    
