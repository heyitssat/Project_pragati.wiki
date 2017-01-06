# HOW TO START

First you need to install localhost server to open all php scripts on your system. We have used LAMP server as we worked on linux.
XAMPP or WAMP can be used by windows user.

##### [LAMP installation page]()


### CKEDITOR
Link : http://ckeditor.com/download

### KCFINDER
Link : https://kcfinder.sunhater.com/download

#### How to integrate Kcfinder with CKEditor:

>To make KCFinder the default file manager for CKEditor you should edit config.js file located in the CKEditor's installation directory:

        CKEDITOR.editorConfig = function(config) {
        // ...
        config.filebrowserBrowseUrl = '/kcfinder/browse.php?opener=ckeditor&type=files';
        config.filebrowserImageBrowseUrl = '/kcfinder/browse.php?opener=ckeditor&type=images';
        config.filebrowserFlashBrowseUrl = '/kcfinder/browse.php?opener=ckeditor&type=flash';
        config.filebrowserUploadUrl = '/kcfinder/upload.php?opener=ckeditor&type=files';
        config.filebrowserImageUploadUrl = '/kcfinder/upload.php?opener=ckeditor&type=images';
        config.filebrowserFlashUploadUrl = '/kcfinder/upload.php?opener=ckeditor&type=flash';
        // ...
        };

>Modify /kcfinder/ to match your KCFinder installation path. There is an option to apply this configuration using CKEditor's API.

### PHP Mailer
Link : https://github.com/PHPMailer/PHPMailer