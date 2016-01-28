# GCODE POST Interface

Did you know?  You can post Gcode from any app to https://ip-of-laserweb/api/upload?

See https://github.com/openhardwarecoza/LaserWeb/blob/master/server.js#L106 and https://github.com/openhardwarecoza/LaserWeb/blob/master/i/main.js#L300

## AJAX Example:

You can use this example in your own applications. Preferably make the LaserWeb IP configurable, many of our users run it on a Pi or something not-local

```
var myGCodeSstoredinaVariableHere = "G1 F10000 Z-3 \n G1 F6500 X10 Y10 \n G1 F6500 X10 Y52.965154503616 \n G1 F6500 X18.2182774490467"

function SendGcodeToLaserweb() {
    var alert = showAlert("Sending gcode to LaserWeb", "alert-info", false);
    $.ajax({
        url: "http://ip-of-laserweb/api/upload",  // Or Use a relative  url
        type: "POST",
        data: { val: myGCodeSstoredinaVariableHere },
        dataType: "json",
    })
    .done(function (content) {
        alert.remove();
    })``
    .fail(function (e) {
        alert.remove();
        showAlert("Failed to post gcode data to LaserWeb", "alert-danger");
    });
}
```