### RuleMatcher.json ###
RuleMatcher.json is the entry file for all ``rule files``. This file specifies each rule file's location, type, version etc. 

It's located at http://factpub.org/public/fact_extractor/

RuleMatcher.json is an json object, with attribute "version" and "Rules". The value of "Rules" is an json array where each element corresponds to one rule with (optional) attributes "type", "inputFilePath", "inputFileVersion", "description", and "match".

* "type" attribute: categorical attribute taking values from {"postag",  "regExp", "preBuiltWordList"}.  
    + "postag": indicating the "inputFilePath" contains only postags (one postag per line). Its semantics is to extract words whose postags are in "inputFilePath".  
    + "regExp": indicating the "inputFilePath" contains only regular expressions (one regular expression per line). Its semantics is to extract words at least one substring (or itself) of which satisfies a regular expression in "inputFilePath".  
    + "preBuiltWordList": indicating the "inputFilePath" contains phrases (one phrase per line). The program will preprocess the phrases to "sequences" (with tokenized words and stems) and compare it with an input sentence (in the format of "sequence")  
* "inputFilePath": the path of a rule file.  
* "inputFileVersion": the version of the input file recorded in RuleMatcher.json. This may be different from version in the actually rule file.  
* "description": for reading purpose. No effect on fact extraction.  
* "match": for "preBuiltWordList" only. If "match" is not null (typically "contain") then the semantics of matching is changed to find any word in an input sentence that contains a word in "inputFilePath". Noted that if "match" is set to be not null, then every word in "inputFilePath" should be single word phrase, otherwise "match" will be overwritten by computer to null. This is useful for extracting words that have hyphens.  

### RuleFile ###

The first line of the file should indicating the version of the file in the format "--version:\*\*\*". A warning will be thrown if the version recorded in the rule file is different from that of RuleMatcher.json.

Each line is one phrase (one postag, or one regular expression, or a phrase).

### Examples ###

* An example of RuleMatcher.json:

>{   
>  "version":1.0,  
>   "Rules":[  
>     {  
>    "type": "preBuiltWordList",  
>    "match": "contain",  
>    "inputFilePath":"operator_1.txt",  
>    "inputFileVersion": "1.0",  
>    "description": "preBuiltWordList"  
>  }  
>  ],  
>  "readme": "The first line of each file should be in format --version:1.0"  
>}  
>

* An example of rule file "operator_1.txt":

> \+  
> \-  
> /  


 

