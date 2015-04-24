First, you need to configure new module.

Example
-----------------
```php
    'modules' => [
        'redactor' => 'yii\redactor\RedactorModule',
    ],
```

Options
-----------------
<table>
<tr><td> <b>Module option</b> </td><td> <b>Description</b> </td></tr>
<tr><td> uploadDir </td><td> Path to directory on web server file system (directory to store files) </td></tr>
<tr><td> uploadPath </td><td> Url to directory on web server (base url to access files) </td></tr>
</table>

:bell: **Note:** You need to create uploads folder and chmod and set security for folder upload
reference: [Protect Your Uploads Folder with .htaccess](http://tomolivercv.wordpress.com/2011/07/24/protect-your-uploads-folder-with-htaccess/),
[How to Setup Secure Media Uploads](http://digwp.com/2012/09/secure-media-uploads/)

:blue_book: More information about module configuration: http://www.yiiframework.com/doc-2.0/guide-structure-modules.html#using-modules
