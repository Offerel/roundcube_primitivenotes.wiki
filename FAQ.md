# How is the path to the notes is calculated?
The path consists of: `$config['notes_basepath'] + <Roundcube username> + $config['notes_folder']`. This is an absolute path. This construct ensures that every user has his own folder for his notes. For example, if you have the following config: 
```
$config['notes_basepath'] = '/mnt/hdd/homes/';
$config['notes_folder'] = '/Notes/';
```
and your username in Roundcube is fox example someone@domain.com, the resulting path `/mnt/hdd/homes/example someone@domain.com/Notes/`. This directory must be writeable to the webserver user.

# Why is Roundcube's standard editor not used?
In principle, this would work. However, TinyMCE has various problems with external content and other shortcomings. CKEditor is therefore used as the standard HTML editor. In config.inc.php you can switch the editor accordingly with `$config['html_editor']`. However, the default is CKEditor.

# Which formats are supported?
Supported formats are HTML, TXT, Markdown, PDF, JPG and PNG. For the formats HTML, TXT and Markdown you can change the content of the note, the name and the keywords. For the formats PDF, JPG and PNG only name and keywords. Standard format is HTML. HTML is also used for new notes.

# How are the keywords of the notes stored?
These are saved as part of the file name of a note. In this way, the schema remains identical across all formats. The naming scheme is compatible with the format used by TagSpaces. The naming of a file is done according to the scheme <Note name><opening square bracket><List of keywords separated by blanks><closing square bracket><File name extension> Example:"New note[keyword keyword2].html".

# What is a YAML header?
A YAML header hold some metadata like information's in a file. In case for YAML support in PrimitiveNotes, it's supported only for markdownfiles. You can enable the YAML header support in the config file, if you set $config['yaml_support'] = true;. If it set to false, the old behavior is used and the tags are saved in the filename. This feature is useful when you work with other editor's like "Epsilon Notes" or "QOwnNotes". You can find more about YAML headers at http://epsilonexpert.com/e/info/tags.php?i=1