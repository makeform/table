# Change Logs

## v3.1.2

 - `export`: one column group per row ( `第 N 筆 / field title` ), with a `placeholder` column when there is no row
 - upgrade `@plotdb/srcbuild` and `fedep` ( npm audit: no high / critical left )


## v3.1.1

 - apply `field.display` from `@makeform/table:init` to adder fields as well, so fields in the add popup
   of blocks such as `@makeform/section` show titles under `@grantdash/composer`.


## v3.1.0

 - support `@makeform/table:init` pubsub event for blocks extending table to config table.
   currently supports `field.display` for overriding the default `inline` display mode of fields,
   so blocks overwriting table DOM without header ( e.g., `@makeform/section` ) can show field titles:

       pubsub.fire \@makeform/table:init, {field: {display: \block}}


## v3.0.3

 - upgrade dependencies


## v3.0.2

 - fix bug: table is considered valid when there are unfinished fields. validate should return object with status when there isn't error.


## v3.0.1

 - fix bug: state should be 1 if calculation result is -Infinity in validation function


## v3.0.0

 - support `@grantdash/composer` host
 - default `inline` display mode for fields
 - fix bug: premature validation due to incorrect assignment of option and negligence to check force option.
 - fix comment typo


## v2.0.1

 - tweak `add` button layout to prevent text overflow


## v2.0.0

 - tweak DOM based on updated `@makeform/common` DOM structure.


## v1.3.0

 - support `no-header` flag
 - update readme for configs


## v1.2.4

 - add `no-data-cell` ld selector for programmatically deciding colspan for `no-data-cell` to prevent layout issue
 - explicitly set button cell size
 - use css class for adder-field and add css to prevent content overflow and interaction


## v1.2.3

 - make table layout fixed for consistent table cell size


## v1.2.2

 - ensure inner widget validated with `init:true` for not-yet-rendered widgets to prevent inconsistent validation status between inside and outside.


## v1.2.1

 - tweak error style
 - hide adder fields
 - deserialize only if needed
 - upgrade dependencies


## v1.2.0

 - use `新增` to replace `加入``
 - support `entry-name` selector


## v1.1.4

 - use `mf-note` to replace styling in note-related tag.
 - support `note` selector
 - add `m-edit` for error hint


## v1.1.3

 - fix bug: i18n change doesn't affect fixed content in `popup-input` 


## v1.1.2

 - add `desc` field.


## v1.1.1

 - remove label nowrap style to prevent form overflow to affect overall layout


## v1.1.0

 - add header block for information such as title, description and limitation.


## v1.0.4

 - tweak cell alignment to top


## v1.0.3

 - remove row block info to correctly support re-editing of a previously existed key


## v1.0.2

 - tweak margin after widget
 - upgrade dependencies to fix vulnerabilities


## v1.0.1

 - adder fields should be always optional, otherwise user may think those fields are also mandatory.


## v1.0.0

 - init release

