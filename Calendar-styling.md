## CSS override

Use libraries override in `my_theme.info.yml`

```
libraries-override:
  react_calendar/react_calendar:
    css:
      theme:
        js/build/static/css/react_calendar.css: css/overrides/react_calendar.css
```

## Multiline display of events title

Use ellipsis on rows content for inline titles.
Don't forget vendor prefixes, use e.g. [PostCSS](https://postcss.org/).

    .rbc-ellipsis,
    .rbc-row-segment .rbc-event-content {
        display: block;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }

Remove it for multiline display

    .rbc-ellipsis,
    .rbc-row-segment .rbc-event-content {
        display: block;
    }