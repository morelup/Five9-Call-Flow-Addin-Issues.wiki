# Summary
The Wav File Manager is a part of the Five9 Call Flow Add-in for Visio.  It allows TSV (tab/tilde) or CSV files to define a list of prompts to generate TTS wavs and upload them onto a domain. The application is also capable of handling multi-language support (though enunciation is limited to the most common languages).  It accomplishes TTS generation using Amazon Polly to allow for more natural sounding TTS.

Once wav files are provided the application can also upload pre-recorded wav files using the same file structure.

The Five9 Addin itself is able to parse the shape data from the call flow to create a prompt list CSV file to be used by the Wav File Manager for automated upload directly from documentation.

 
# Instructions
## Populating TSV/CSV file
1. By default the system uses Tab Delimited files for its generation
   1. Since TTS verbiage often contains commas, it is easier to use a different delimiter than commas
   2. The system is also capable of using comma (,) or tilde (~) delimitation as well which is more supported by excel.
2. Under the Utilities drop down menu, you can download a copy of the TSV/CSV template
   1. Prompt Name
      1. Must follow normal prompt naming limitations
   2. Description
      1. Enter a description for the prompt, note that the Five9 API has a length limitation for this field so it is suggested to keep the character size under 25
   3. Default|en-US|Joanna
      1. Even if not populating the default language, this column is required, do not change anything except the voice choice at the end.  
         * If this is not a new prompt you can leave the value empty in any data rows and the default prompt will not be overwritten
      2. Populates the Default language prompt
   4. fr-CA|fr-CA|Lotte
      1. Optional multi language column
         * You can have zero to as many columns after the default column for non-default language support
      2. [0]
         * This is the “Five 9” language to upload to
         * Note that Five9 Configuration API does not support API uploading to the 2 letter languages.  So you can not upload to es but you can upload to es-ES
      3. [1]
         * This is the “Amazon Polly” language you want the TTS engine to use
         * https://docs.aws.amazon.com/polly/latest/dg/SupportedLanguage.html
      4. [2]
         * This is the “Amazon Polly” voice you want the TTS engine to use
         * https://docs.aws.amazon.com/polly/latest/dg/voicelist.html 
## Domain Credentials
1. Enter VCC administrator credentials for target server
   1. Note that this application will log out any active session using these credentials while the application runs
## Load TSV
1. Click the Load TSV file to find a Tab delimited file containing the information you wish to upload
   1. Selecte the tilder or CSV check boxes if you prefer to use “~” or “,”
2. If you do not have this document handy, links to Amazon Polly’s languages and voices are provided in this section
## TTS Bulk Generator
1. This button will begin the TTS generation and uploading to your server, any errors will be presented in a popup window
2. Currently there is no progress window being displayed
3. Known bug
   1. Once generation is complete you will get a popup letting you know that in your temporary folder is a working directory with intermediate files that need to be manually deleted.  This is due to a problem with the third party conversion software not wanting to drop a file lock and just needs a solution researched.  Until then you can just go to your windows temp folder and delete the working directory provided by the popup.
## Bulk Wav Uploader
1. The file loaded earlier should be populated with wav file names (full file name “file.wav”).  This button will then upload those pre-recorded wav files onto the server
2. If the files are loaded into multiple folder locations it is advisable to use the “Use Full Paths rather than Folder Browser” option which means you want the file names in the loaded TSV/CSV to be “c:\folder location\file.wav”.
3. Note that there is no file conversion happening so the files must be in the correct mu-law format to be uploaded.

```
Prompt Name,Description,Default|en-US|Joanna
CA_Holiday,Prompt,CA_Holiday.wav
CA_Outage,Prompt,CA_Outage.wav
```

# Five9 Call Flow Add-in
When using the call flow addin, the updated five9 shapes have been coded to allow the “Compile Automated Tables” export function to create an uploadable CSV file of all prompts in shapes from the visio document.
Please note that the visio addin is a work in progress, and not all shapes are 100% supported yet. There may be some cleanup that has to happen with the table after generation.
