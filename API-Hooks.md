## toolbar5eReady

The enhancement suite module has a hook called `toolbar5eReady`, which allows other modules to add content to the sidebar created by the enhancement suite. This specific hook applies only to the `dnd5e` system, because it is the only system the enhancement suite currently supports.

```javascript
Hooks.on('toolbar5eReady', (html) => {
    const button = $('<button class="btn btn-small btn-dark button-name">Button Label</button>');

    $('.button-name').remove();
    html.append(button);

    // Handle button clicks
    button.off('click').on('click', ev => {
        // button behavior
    });
});
```