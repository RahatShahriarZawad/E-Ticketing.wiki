# Coding Standards:

***
## Imports, Blank Lines, and the Indentations:

***

The import should be in a particular sequence. At first, the standard libraries, then the third party, and at the last, the local libraries should be imported. There should be two blank lines surrounding classes and top-level functions. The methods inside of the class should be surrounded by a single blank line only. The preferred method of indentation is spaces, the 4 spaces.

import standard_library_import_a

def top_level_function(argument):

print(argument)

## Naming Conventions

***

Use grammatically correct variable names, the class name should start with an uppercase and must follow camelCase convention If more than two words are to be used. In the same way, a function name should be joined with an underscore, and it must be lowercase. 

def grade(self, marks_obtained):

GRACE = 2

marks_obtained = GRACE + marks_obtained

## Exception Names

***

Exceptions should be classes, the class naming convention applies here. However, the suffix “Error” on your exception names (if the exception actually is an error).
class WidgetNotFoundException extends Exception {}

function use_widget($widget_name) {
  

$widget = find_widget($widget_name);


  if (!$widget) {


    throw new WidgetNotFoundException("Widget '$widget_name' not found.");
  }


}