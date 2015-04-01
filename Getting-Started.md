To start using FiNeR, you must import its main module:
```fortran
USE Lib_INI_IO
```
The library exposes only two *objects*:

+ the derived type `Type_File_INI` object that has all you need for handling your configuration files;
+ the procedure  `ini_autotest` used to testing purposes;

In the following the `Type_File_INI` API is deeply detailed.

### Public members

`Type_File_INI` has 3 public members:

+ `filename`: a deferred length allocatable string containing the eventual file name path;
+ `Ns`: the number of sections;
+ `opt_sep`: the character separator for option name/value.

The string `filename` can be automatically set when loading or saving a file, but it can also be directly manipulated by the user.

The integer `Ns` is handled internally and should not be modified by the user. It is publicly exposed to allow user to loop over all sections.

The character separator `opt_sep` has a default value of `=` and indicates the separator symbol between option **name** and option **value**. It can be set when loading a file, but it can also be directly manipulated by the user.

### Public methods

`Type_File_INI` has many public methods:

| Method name                    | Description                                           |
| -----------                    | -----------                                           |
| [`free`](#free)                | free dynamic memory deleting all file data            |
| [`load`](#load)                | load file data                                        |
| [`has_option`](#hasoption)     | inquire the presence of an option                     |
| [`has_section`](#hassection)   | inquire the presence of a section                     |
| [`section`](#section)          | get section name once provided an index               |
| [`option`](#option)            | get option name once provided an index                |
| [`index`](#index)              | get index of a section (option) once provided name(s) |
| [`count_values`](#countvalues) | count the number of values of an option               |
| [`add`](#add)                  | add a section and or option                           |
| [`get`](#get)                  | get option value                                      |
| [`del`](#del)                  | remove a section and or option                        |
| [`items`](#items)              | return a list of couples option name/value            |
| [`loop`](#loop)                | loop over options of a section or all options         |
| [`print`](#print)              | pretty print file data                                |
| [`save`](#save)                | save file data                                        |

For the full API documentation see [GitHub Pages](http://szaghi.github.io/FiNeR/index.html).

#### <a name="free"></a> `free` method

This method is used for safely free file memory of a previously used variable for further utilizations:
```fortran
USE Lib_INI_IO
...
type(Type_File_INI):: ini
...
! loading some data
call ini%load(filename='foo.ini')
! do something with this data
...
! now it is time to prepare ini variable for a new usage
call ini%free
```

#### <a name="load"></a>  `load` method

This method is used for loading data formatted as INI standard. It takes 4 optional parameters:

```fortran
character(1), optional, intent(IN)::  separator
character(*), optional, intent(IN)::  filename
character(*), optional, intent(IN)::  source
integer(I4P), optional, intent(OUT):: error
```
+ `separator` can be used to set `opt_sep` to a custom value directly during the data loading, e.g. if your data uses `:` symbol instead of `=`;
+ `filename` is the path of the INI file and it is used to set also the public member with the same name;
+ `source` is a string containing the INI data; it can be used as an alternative to the parsing of physical file;
+ `error` an error flag for external errors trapping system.

It is worth noting that one between `filename` and `source` must be passed: if `filename` is passed it has the priority with respect `source` that is used only if `filename` is not passed.

It can be invoked as:
```fortran
USE Lib_INI_IO
...
type(Type_File_INI)::           ini
character(len=:), allocatable:: source
...
! loading from an external file
call ini%load(filename='foo.ini', separator=':')
! or from an internal source
call ini%free
source='[section-1]'//new_line('A')//   &
         'option-1 = one'//new_line('A')//&
         'option-2 = 2.'//new_line('A')// &
         '           3. ; this is an inline comment'//new_line('A')// &
         'option-3 = bar ; this is an inline comment'//new_line('A')//&
         '[section-2]'//new_line('A')//   &
         'option-1 = foo'
call ini%load(source=source)
```

#### <a name="hasoption"></a> `has_option` method

This method scans the sections array and within each section it searches for the requested (by name) option. The first matching occurrence is returned. Optionally, the name of the section containing the first occurrence found can be returned.

```fortran
USE Lib_INI_IO
...
type(Type_File_INI):: ini
character(100)::      sec_name
...
! do your stuff for populating ini
...
if (ini%has_option(option='bar')) then
  ! yes, bar is there...
endif
...
! if you want to know the name of the section cantaining the first matching occurence
if (ini%has_option(option='bar', section=sec_name)) then
  ! yes, bar is in sec_name
endif
```
It is worth noting that `section` argument is a deferred length string, but it is not allocatable, thus if the actual section name is longer than the buffer used as argument the returned name is truncated.

#### <a name="hassection"></a>  `has_section` method

This method scans the sections for the requested (by name) section. The first matching occurrence is returned.

```fortran
USE Lib_INI_IO
...
type(Type_File_INI):: ini
...
! do your stuff for populating ini
...
if (ini%has_section(section='foo')) then
  ! yes, foo is there...
endif
```
#### <a name="section"></a> `section` method

This method is getting a section name once an index is provided. This is an helper method for allowing the end user to perform a loop over the sections. As a matter of facts, sections data are stored into a private member of the INI file, thus they cannot be directly accessed outside the library. These data can be manipulated only by the provided public methods.

A typical usage of this method is:
```fortran
USE Lib_INI_IO
...
type(Type_File_INI)::           ini
character(len=:), allocatable:: section_name
integer::                       s
...
! do your stuff for populating ini
...
do s=1,ini%Ns ! loop over sections
  section_name = ini%section(s)
  print "(A)", "Section "//section_name//" contains:"
  ...
enddo
```

#### <a name="index"></a> `index` method

This method is something like a dual of the previous one. It returns the index of a section (or of an option into a section) once its name is provided. Because it return `0` is the section (option) is missing, it can also be used as an *integer*-function alternative to the `has_section`/`has_option` methods.

This method is a generic interface to two procedures, whose signatures are:

+ `index(back,section)`;
+ `index(back,section,option)`.

The argument `back` is optional: if it is passed with `.true.` value the last matching occurrence is returned instead of the first one (that is the default behaviour). If only `section` argument is passed, the index returned refers to the matching section into the sections lists. If also `option` argument is passed, the index returned refers to the matching option into the options list of the selected section.

```fortran
USE Lib_INI_IO
...
type(Type_File_INI):: ini
integer::             s,o
...
! do your stuff for populating ini
...
s = ini%index(section='foo')
if (s>0) then
  ! do your stuff with s
endif
o = ini%index(section='foo',option='bar')
if (o>0) then
  ! do your stuff with o
endif
```

#### <a name="countvalues"></a> `count_values` method

This method is useful if an option contains a set of values (more than one) and you want to store them into a Fortran array:

```fortran
USE Lib_INI_IO
...
type(Type_File_INI)::  ini
integer, allocatable:: array(:)
integer::              Nv
...
! do your stuff for populating ini
...
! assuming there is an option like "array = 1, 2, 3, 4, 5" inside the section foo
Nv = ini%count_values(section='foo',option='array')
if (Nv > 0) then
  allocated(array(1:Nv)
  ...
endif
```

#### <a name="add"></a> `add` method

This method adds a section or an option into a section. In case the section already exists nothing is done. In case the option already exists, its value is updated. It worth noting that the number of sections is automatically updated, and the user should not modify the member `Ns`.

```fortran
USE Lib_INI_IO
...
type(Type_File_INI)::  ini
...
call ini%add(section='sec-foo',option='bar',val=-32.1_R8P)
call ini%add(section='sec-foo',option='baz',val=' hello FiNeR! ')
call ini%add(section='sec-foo',option='array',val=[1,2,3,4])
call ini%add(section='sec-bar')
call ini%add(section='sec-bar',option='bools',val=[.true.,.false.,.false.])
```
Note that if you add an option to a section that does not exist, the section is automatically created.

#### <a name="get"></a> `get` method

This method get option value. The buffer for storing can be either a scalar or an array. Presently the supported option value types are:

+ integer;
+ real;
+ character;
+ logical.

```fortran
USE Lib_INI_IO
...
type(Type_File_INI)::  ini
integer, allocatable:: array(:)
integer::              error
...
call ini%add(section='foo',option='array',val=[1,2,3,4])
...
Nv = ini%count_values(section='foo',option='array')
if (Nv > 0) then
  allocated(array(1:Nv)
  call ini%get(section='foo',option='array',val=array,error=error)
  if (error==0) then
    ! do your stuff with array
  endif
endif
```
Note that the error argument is optional.

#### <a name="del"></a> `del` method

This method deletes a section or an option into a section. It worth noting that the number of sections is automatically updated, and the user should not modify the member `Ns`.

```fortran
USE Lib_INI_IO
...
type(Type_File_INI)::  ini
...
call ini%add(section='sec-foo',option='bar',val=-32.1_R8P)
call ini%add(section='sec-foo',option='baz',val=' hello FiNeR! ')
call ini%add(section='sec-foo',option='array',val=[1,2,3,4])
call ini%add(section='sec-bar')
call ini%add(section='sec-bar',option='bools',val=[.true.,.false.,.false.])
...
call ini%del(section='sec-foo',option='bar')
call ini%del(section='sec-bar')
```
Note that if you delete a section all its options are also deleted.

#### <a name="items"></a> `items` method

This method returns an array (list) which elements are couples option **name** option **value** in string form:

```fortran
USE Lib_INI_IO
...
type(Type_File_INI)::           ini
character(len=:), allocatable:: items(:,:)
integer::                       i
...
call ini%add(section='sec-foo',option='bar',val=-32.1_R8P)
call ini%add(section='sec-foo',option='baz',val=' hello FiNeR! ')
call ini%add(section='sec-foo',option='array',val=[1,2,3,4])
call ini%add(section='sec-bar')
call ini%add(section='sec-bar',option='bools',val=[.true.,.false.,.false.])
items = ini%items()
do i=1,size(items,dim=1)
  print "(A)", trim(items(i,1))//' = '//trim(items(i,2))
enddo
```

It is worth noting that all elements of items array are allocated with the maximum length of options names/values.

#### <a name="loop"></a> `loop` method

This method is useful for performing a `while` loop over the options of a section or over all options of file data:

```fortran
USE Lib_INI_IO
...
type(Type_File_INI)::           ini
character(len=:), allocatable:: option(:)
integer::                       s
...
call ini%add(section='sec-foo',option='bar',val=-32.1_R8P)
call ini%add(section='sec-foo',option='baz',val=' hello FiNeR! ')
call ini%add(section='sec-foo',option='array',val=[1,2,3,4])
call ini%add(section='sec-bar')
call ini%add(section='sec-bar',option='bools',val=[.true.,.false.,.false.])
! loop over all options
do while (ini%loop(option=option))
  print "(A)", trim(option(1))//' = '//trim(option(2))
enddo
! loop over all options of section sec-foo
do while (ini%loop(section='sec-foo',option=option))
  print "(A)", trim(option(1))//' = '//trim(option(2))
enddo
! loop over all options, but with section check
do s=1,ini%Ns
  if (ini%section(s) != 'sec-exclude') then
    do while (ini%loop(section=ini%section(s),option=option))
      print "(A)", trim(option(1))//' = '//trim(option(2))
    enddo
  endif
enddo
```

#### <a name="print"></a> `print` method

This method print with a pretty format the file data to the unit specified

```fortran
USE Lib_INI_IO
...
type(Type_File_INI):: ini
integer::             error
character(100)::      errormsg
...
call ini%add(section='sec-foo',option='bar',val=-32.1_R8P)
call ini%add(section='sec-foo',option='baz',val=' hello FiNeR! ')
call ini%add(section='sec-foo',option='array',val=[1,2,3,4])
call ini%add(section='sec-bar')
call ini%add(section='sec-bar',option='bools',val=[.true.,.false.,.false.])
call ini%print(pref='|-->',iostat=error,iomsg=errormsg,unit=stdout)
! if you want to print also the eventual inline comments of options you must use the retain_comments option
call ini%print(pref='|-->',iostat=error,iomsg=errormsg,unit=stdout,retain_comments=.true.)
```

#### <a name="save"></a> `save` method

This method is very similar to `print` one, but it save file data to a physical file. The main difference is that you can pass the file name, not the logical unit.

```fortran
USE Lib_INI_IO
...
type(Type_File_INI):: ini
integer::             error
character(100)::      errormsg
...
call ini%add(section='sec-foo',option='bar',val=-32.1_R8P)
call ini%add(section='sec-foo',option='baz',val=' hello FiNeR! ')
call ini%add(section='sec-foo',option='array',val=[1,2,3,4])
call ini%add(section='sec-bar')
call ini%add(section='sec-bar',option='bools',val=[.true.,.false.,.false.])
call ini%save(iostat=error,iomsg=errormsg,filename='foo.ini')
! if you want to print also the eventual inline comments of options you must use the retain_comments option
call ini%save(iostat=error,iomsg=errormsg,filename='foo.ini',retain_comments=.true.)
```
If `filename` argument is not passed, the file name is taken from the internal public member of `Type_File_INI` with the same name that the user must be handle directly (or that can be automatically set by a previous `load` method invocation with an explicit `filename` argument). If `filename` is passed it is also assigned to the internal public member of `Type_File_INI` with the same name.
