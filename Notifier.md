# [Notifier](https://github.com/360900/tinkergame/wiki/Notifier)

**tinkergame** does many things in the background.
To notify you about the most important ones *(e.g. download start/stop)*,
a system notifier is used.
The used notifier and its command line parameters can be configured in the [Global Menu](https://github.com/360900/tinkergame/wiki/Global-Menu)
_(default is `notify-send` using the **tinkergame icon**)_

Enable `USENOTIFIER` in the [Global Menu](https://github.com/360900/tinkergame/wiki/Global-Menu) to show those messages

For testing the configured notifier, **tinkergame** accepts the `noty` command line parameter _(with an optional 2nd parameter for the shown text message)_
e.g.
`tinkergame noty "Polyommatus dorylas"`
