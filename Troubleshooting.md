This is about issues I've had since
Issues will typically revolve around the logs in error logs. {...} mean that there is removed information such as time and date

# attempt to index field 'registered_country' (a nil value)
## Error log:
```
{...} [error] {...} lua entry thread aborted: runtime error: ...sty-Dynamic-Access-Control/access_functions/blocking.lua:56: attempt to index field 'registered_country' (a nil value)
```
## cause
I believe this might be caused by an issue in the Location DB.
I noticed it happening on a Wednesday and didn't have time to look at it until Friday when the automated geoipupdate had ran again. By then the issue was done.

## Possible solution
Run `geoipupdate` in order to update the geoip db.