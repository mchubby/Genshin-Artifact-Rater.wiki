## Deployment on Railway.app

* Clone this Github repository / [development branch](https://github.com/mchubby/Genshin-Artifact-Rater/tree/flask-api)
* Go to https://railway.app/dashboard and sign in using the Github Oauth option
* In the project creation dialog, select your Github repository.
* Doing so will prompt you to grant access for Railapp to your cloned repository. You will also receive a mail notification from Github as a confirmation.
* Set an [environment variable](https://docs.railway.app/environments) for the project. Put `OCR_SPACE_API_KEY`and the [API key you were mailed](https://ocr.space/OCRAPI)

To save time, you can deploy from this very repository using the 1-step button generated at https://railway.app/button

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/new?template=https%3A%2F%2Fgithub.com%2Fmchubby%2FGenshin-Artifact-Rater%2Ftree%2Fflask-api&envs=OCR_SPACE_API_KEY&OCR_SPACE_API_KEYDesc=Free+OCR.space+api+key+given+at+https%3A%2F%2Focr.space%2FOCRAPI)

It will not be a fork from the original repository / branch, but instead create a brand new repo.

Normally, if you go back to the project on the [Railway dashboard](https://railway.app/dashboard), it should be deployed fairly quickly.

If all goes well, it will be assigned a generated url like random-words-development.up.railway.app (this can be customized in the project deployment options.)
If you click on the URL, it will lead you to the root location `/` with only a `OK` message.


You can now post your image programmatically and obtain its results

    curl https://random-words-development.up.railway.app/upload --upload-file example.png

```json
{"main_score":100,"main_weight":8.0,"rating":"CHILDE:Good while it lasts","raw_results":[["Pyro DMG%",46.6],["DEF%",10.9],["Elemental Mastery",37],["ATK%",14.0],["CRIT DMG%",7.8]],"reason":"","result":"OK","score":74.0493389668802,"sub_score":49.62518740629685,"sub_weight":8.5}
```
### Powershell variant

($PSVersionTable 5 or 7 sth)

Replace with your own URL of course

```pwsh
$filename = '13.png'
$r = $null
try {
  $r = Invoke-RestMethod -Method Put -Infile $filename https://random-words-development.up.railway.app/upload
  $r
  $r | Get-Member
  $r.result -eq "OK"
  $j = $r | ConvertTo-Json -Depth 30 -Compress
  $j
  $r | Export-Clixml -Depth 30 -Encoding UTF8 -Path pwsh_obj1.xml

  $sp = New-Object -ComObject SAPI.SpVoice
  # change accordingly to whatever $sp.GetVoices() returns (language packs)
  $sp.Voice = $sp.GetVoices() | Where-Object { $_.ID -like '*en-us*'}
  $sp.Speak("Score is {0:n1}" -f $r.score)
} catch { $_.Exception.GetType(); $_; $_.Exception.Response }

```

## Client-side ShareX capturing script

See https://github.com/mchubby/Genshin-Artifact-Rater-ShareX

## Local deployment (Python 3.8+)

```powershell
$env:OCR_SPACE_API_KEY = '*********'

python -m venv venv

.\venv\Scripts\Activate.ps1

pip install -r requirements.txt --upgrade

python rate_artifact_rest.py

    curl 127.0.0.1:5000/upload --upload-file example.png

```
