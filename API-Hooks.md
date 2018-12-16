## toolbarReady

The enhancement suite module has a hook called `toolbarReady`, which allows other modules to add content to the toolbar created by the enhancement suite. This hook applies to the toolbar on the actor sheet for all supported systems. Currently only supporting `dnd5e`.

```javascript
Hooks.on('toolbarReady', (html, actor) => {
    const button = $('<button class="btn btn-small btn-dark button-name">Button Label</button>');

    $('.button-name').remove();
    html.append(button);

    // Handle button clicks
    button.off('click').on('click', ev => {
        // button behavior
    });
});
```

## toolbar5eReady

This specific hook applies only to the `dnd5e` system, because it is the only system the enhancement suite currently supports.

```javascript
Hooks.on('toolbar5eReady', (html, actor) => {
    const button = $('<button class="btn btn-small btn-dark button-name">Button Label</button>');

    $('.button-name').remove();
    html.append(button);

    // Handle button clicks
    button.off('click').on('click', ev => {
        // button behavior
    });
});
```