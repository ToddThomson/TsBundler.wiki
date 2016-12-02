```
import * as tsb from "tsbundler";
var gulp = require( "gulp" );

var bundlerOptions: tsb.BundlerOptions  = {
    logLevel: 0,
    verbose: true
};

var bundleBuilder = tsb.builder( "./src", bundlerOptions );

bundleBuilder.src()
    .pipe( gulp.dest( "./dist" ) );
```