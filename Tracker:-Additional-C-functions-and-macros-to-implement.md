<html><head></head><body><p>Here is the updated table with <strong>"DONE"</strong> at the top, followed by <strong>"IN TEST"</strong>, <strong>"TODO"</strong>, and finally <strong>"DELAYED"</strong> at the bottom.</p>

<html><head></head><body><p>Here’s the fully updated table where <strong>all "MIXED" functions are now marked as DELAYED</strong>, while keeping the original order of statuses (<strong>DONE</strong>, <strong>IN TEST</strong>, <strong>TODO</strong>, <strong>DELAYED</strong>) and grouping <strong>1D</strong> before <strong>2D</strong> functions.</p>
<hr>
<h3><strong>Sorted and Grouped Table</strong></h3>

<html><head></head><body><p>Here’s the table sorted in <strong>alphabetical order by function name</strong>, disregarding status:</p>
<hr>
<h3><strong>Alphabetically Sorted Table</strong></h3>

Complete | Macro Name | Description
-- | -- | --
DONE | PerlOMP_1D_Array_TO_1D_FLOAT_ARRAY | Converts a 1D Perl array to a C array of floats.
TODO | PerlOMP_1D_Array_TO_1D_FLOAT_ARRAY_r | A threaded version of the function that converts a 1D Perl array to a C array of floats.
DONE | PerlOMP_1D_Array_TO_1D_INT_ARRAY | Converts a 1D Perl array to a C array of integers.
DELAYED | PerlOMP_1D_Array_TO_1D_MIXED_ARRAY | Converts a 1D Perl array with mixed data types to a generic C array.
IN TEST | PerlOMP_1D_Array_TO_1D_STRING_ARRAY | Converts a 1D Perl array to a C array of strings.
TODO | PerlOMP_1D_FLOAT_ARRAY_TO_Array | Converts a C array of floats to a 1D Perl array.
TODO | PerlOMP_1D_INT_ARRAY_TO_Array | Converts a C array of integers to a 1D Perl array.
DELAYED | PerlOMP_1D_MIXED_ARRAY_TO_Array | Converts a generic C array to a 1D Perl array with mixed data types.
IN TEST | PerlOMP_1D_Array_NUM_ELEMENTS | Returns the number of elements in a 1D Perl array.
TODO | PerlOMP_VERIFY_1D_Array | Checks if a Perl variable is a valid 1D array reference.
TODO | PerlOMP_FREE_FLOAT_ARRAY | Frees a C array of floats created from a Perl structure.
DELAYED | PerlOMP_FREE_MIXED_ARRAY | Frees a C array with mixed data types created from a Perl structure.
IN TEST | PerlOMP_2D_AoA_NUM_COLS | Returns the number of columns in a 2D Perl array of arrays.
IN TEST | PerlOMP_2D_AoA_NUM_ROWS | Returns the number of rows in a 2D Perl array of arrays.
TODO | PerlOMP_2D_AoA_TO_2D_FLOAT_ARRAY | Converts a 2D Perl array of arrays to a 2D C array of floats.
TODO | PerlOMP_2D_AoA_TO_2D_STRING_ARRAY | Converts a 2D Perl array of arrays to a 2D C array of strings.
TODO | PerlOMP_2D_AoA_TO_2D_STRING_ARRAY_r | A threaded version of the function that converts a 2D Perl array of arrays to a 2D C array.
DONE | PerlOMP_2D_AoA_TO_2D_INT_ARRAY | Converts a 2D Perl array of arrays to a 2D C array of integers.
DELAYED | PerlOMP_2D_AoA_TO_2D_MIXED_ARRAY | Converts a 2D Perl array of arrays with mixed data types to a generic 2D C array.
TODO | PerlOMP_2D_FLOAT_ARRAY_TO_AoA | Converts a C 2D array of floats to a 2D Perl array of arrays.
TODO | PerlOMP_2D_INT_ARRAY_TO_AoA | Converts a C 2D array of integers to a 2D Perl array of arrays.
DELAYED | PerlOMP_2D_MIXED_ARRAY_TO_AoA | Converts a generic 2D C array to a 2D Perl array of arrays with mixed data types.
TODO | PerlOMP_2D_STRING_ARRAY_TO_AoA | Converts a C 2D array of strings to a 2D Perl array of arrays.
TODO | PerlOMP_VERIFY_2D_AoA | Checks if a Perl variable is a valid 2D array of arrays reference.
TODO | PerlOMP_FREE_2D_FLOAT_ARRAY | Frees a 2D C array of floats created from a Perl structure.


<hr>
<h3><strong>Sorting Rules Applied:</strong></h3>
<ol>
<li><strong>Sorted alphabetically by function name, ignoring status.</strong></li>
<li><strong>1D functions appear before 2D functions naturally due to naming.</strong></li>
<li><strong>Threaded (<code>_r</code>) versions stay immediately after their base function.</strong></li>
<li><strong>No changes to function descriptions or categories.</strong></li>
</ol>

### **Verification Functions and Macros for Array Contents**

| **Complete** | **Macro Name**                          | **Description**                                                                                 |
|--------------|-----------------------------------------|-------------------------------------------------------------------------------------------------|
| **TODO**     | `PerlOMP_VERIFY_1D_Array`               | Checks if a Perl variable is a valid 1D array reference.                                         |
| **TODO**     | `PerlOMP_VERIFY_2D_AoA`                 | Checks if a Perl variable is a valid 2D array of arrays reference.                              |
| **TODO**     | `PerlOMP_VERIFY_1D_FLOAT_ARRAY`         | Verifies that the 1D array contains only floats.                                                |
| **TODO**     | `PerlOMP_VERIFY_1D_INT_ARRAY`           | Verifies that the 1D array contains only integers.                                              |
| **TODO**     | `PerlOMP_VERIFY_1D_DOUBLE_ARRAY`        | Verifies that the 1D array contains only doubles.                                               |
| **TODO**     | `PerlOMP_VERIFY_1D_CHAR_ARRAY`          | Verifies that the 1D array contains only characters (strings).                                  |
| **TODO**     | `PerlOMP_VERIFY_1D_MIXED_ARRAY`         | Verifies that the 1D array contains mixed types (if needed, use type-specific checks).          |
| **TODO**     | `PerlOMP_VERIFY_2D_FLOAT_ARRAY`         | Verifies that the 2D array of arrays contains only floats.                                      |
| **TODO**     | `PerlOMP_VERIFY_2D_INT_ARRAY`           | Verifies that the 2D array of arrays contains only integers.                                    |
| **TODO**     | `PerlOMP_VERIFY_2D_DOUBLE_ARRAY`        | Verifies that the 2D array of arrays contains only doubles.                                     |
| **TODO**     | `PerlOMP_VERIFY_2D_STRING_ARRAY`        | Verifies that the 2D array of arrays contains only strings.                                     |
| **TODO**     | `PerlOMP_VERIFY_2D_MIXED_ARRAY`         | Verifies that the 2D array of arrays contains mixed data types.                                 |

