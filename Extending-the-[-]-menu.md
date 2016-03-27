```
var myFileMenuPlugin = {
    attach: function (menu) {
        menu.addMenuEntry({
            id: 'abc',
            displayName: 'Menu display name',
            iconClass: 'icon-filetype-text',
            actionHandler: function () {
                console.log('do something here');
            }
        });
    }
};
OC.Plugins.register('OCA.Gallery.NewFileMenu', myFileMenuPlugin);
```

This will register a new menu entry in the [+] menu of the gallery app. The method attach() is called once the menu is built. This usually happens right after the click on the button.

See the [official documentation](https://doc.owncloud.org/server/9.0/developer_manual/app/js.html#extending-the-new-menu-in-the-files-app) for more information