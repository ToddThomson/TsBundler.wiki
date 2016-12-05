```
import * as tsb from "tsbundler";

var bundlerOptions: BundlerOptions  = {
    logLevel: 0,
    verbose: true,
    outputToDisk: true
};

var bundleBuilder = tsb.builder( "./src", bundlerOptions );

bundleBuilder.build( ( result: BuildResult ) => {
    if ( !result.succeeded ) {
        console.log( "build failed" );
    } else {
        console.log( "build succeeded" );
    }
});
```