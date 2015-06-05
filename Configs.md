## Install Gulp
Package.json: $ npm init

Gulp: $ npm install -g gulp

Dependencies: $ npm install --save-dev gulp gulp-util

Plugins: $ npm install --save-dev gulp-uglify gulp-concat

PostCSS: $ npm install --save-dev gulp-postcss

Plugins for future:
https://www.npmjs.com/package/gulp-sass

https://www.npmjs.com/package/gulp-jshint

https://www.npmjs.com/package/gulp-livereload

## Configure Gulp
1) Create in the root gulpfile.js

```javascript
var gulp = require('gulp'),
    gutil    = require('gulp-util'),
    uglify  = require('gulp-uglify'),
    concat  = require('gulp-concat'),
    postcss = require('gulp-postcss'),
    autoprefixer = require('autoprefixer-core'),
    mqpacker = require('css-mqpacker'),
    csswring = require('csswring');
```

2) Define the tasks
JS Minification
```javascript
gulp.task('js', function () {
    gulp.src('./js/*.js')
        .pipe(uglify())
        .pipe(concat('all.js'))
        .pipe(gulp.dest('./js'));
});
```
PostCSS
```javascript
gulp.task('css', function () {
    var processors = [
        autoprefixer({browsers: ['last 1 version']}),
        mqpacker,
        csswring
    ];
    return gulp.src('./src/*.css')
        .pipe(postcss(processors))
        .pipe(gulp.dest('./dest'));
});
```

3) Run tasks
```javascript
gulp.watch('./js/*', function () {
     gulp.run('js');
});

// this triggers in default task while passing the params

gulp.task('default', ['express', 'watch'], function(){
    gulp.run('js');
});
```
// write 'gulp _taskname_' everytime in console when you need to run any task.

'gulp' command runs all the tasks consequently. It's a build.

## FYI
[About Gulp](http://code.tutsplus.com/tutorials/managing-your-build-tasks-with-gulpjs--net-36910)

[Gulp plugin PostCSS](https://github.com/postcss/gulp-postcss)

[Postcss](https://github.com/postcss/postcss)

[Postcss playground](https://sneakertack.github.io/postcss-playground/)