## Usage widget in view

Widgets are primarily used in [views](http://www.yiiframework.com/doc-2.0/guide-structure-views.html). You can call the [yii\base\Widget::widget()](http://www.yiiframework.com/doc-2.0/yii-base-widget.html#widget()-detail) method
to use a widget in a view. The method takes a [configuration](http://www.yiiframework.com/doc-2.0/guide-concept-configurations.html) array for initializing
the widget and returns the rendering result of the widget. For example, the following code inserts a redactor widget which is configured to use the Russian language, show source button and keep the input in the `post_content` attribute of `$model`.

```php
<?php
use yii\redactor\widgets\Redactor;
?>
<?= Redactor::widget([
    'model' => $model,
    'attribute' => 'post_content',
    'clientOptions' => [
        'buttonSource' => true,
        'language' => 'ru',
    ],
]) ?>
```

***

Redactor can be also used with ActiveForm widget.

```php
<?php
use yii\widgets\ActiveForm;
use yii\helpers\Html;
use yii\redactor\widgets\Redactor;
?>

<?php $form = ActiveForm::begin(['id' => 'post-form']); ?>

    <?= $form->field($model, 'title') ?>

    <?= $form->field($model, 'post_content')->widget(Redactor::className(), [
        'clientOptions' => [
            'buttonSource' => true,
            'language' => 'ru',
        ],
    ]) ?>

    <div class="form-group">
        <?= Html::submitButton('Create') ?>
    </div>

<?php ActiveForm::end(); ?>
```

:blue_book: More information about usage widgets: http://www.yiiframework.com/doc-2.0/guide-structure-widgets.html

### Options

Widget client options are used to configure view and settings Redactor control.

<table>
<tr><td> <b>Widget client option</b> </td><td> <b>Type</b> </td><td> <b>Description</b> </td></tr>
<tr><td> buttonSource </td><td> boolean </td><td> This setting adds HTML code view button to the toolbar </td></tr>
<tr><td> fileUpload </td><td> string </td><td> Url to controller action responsible for upload and save files </td></tr>
<tr><td> imageManagerJson </td><td> string </td><td> Url to controller action responsible for image browsing </td></tr>
<tr><td> imageUpload </td><td> string </td><td> Url to controller action responsible for upload and save image files </td></tr>
<tr><td> language </td><td> string </td><td> This setting specify language of all toolbar labels </td></tr>
</table>

:blue_book: More options on website: http://imperavi.com/redactor/docs/settings/
