Both `.xml` and `.yml` files are supported for both beamline and single HardwareObjects. This documentation is assuming using mixture of both.

## `beamline_config.yml` - Beamline configuration

### `_initialise_class`

Defines the class of the beamline object being configured. Instance of this class will become a container for other hardware objects.

#### `_initialise_class:class`

Class of the object. Format of python object: `package.file.ObjectClass`

#### `_initialise_class:[keyword]`

Other `[keyword]`, different than `class`, will be passed as `kwargs` to the `init()` of the beamline object.

Example:
```yml
_initialise_class:
    class: mxcubecore.HardwareObjects.Beamline.Beamline
    mode: devel
```

### `_objects`

Defines the objects belonging to the beamline. Types of objects can include:
- Hardware
- Procedures
- Analysis

### `[keyword]`

Other global keywords will become attributes of the main object. You can put any keyword here, just how your class needs.

Example
```yml
_initialise_class:
    class: MyClass

advanced_methods:
  - MeshScan
  - XrayCentering

tunable_wavelength: true
```

will result in python pseudocode:

```python
beamline = MyClass()
beamline.advanced_methods = ["MeshScan", "XrayCentering"]
beamline.tunable_wavelength = True
```

## `[hardware].xml` - Hardware configuration

Tags have:

- name
- attributes with values
- content

If the tags content is simple string, it will be parsed into a basic python type property.

Supported value (in general) types are all basic python types:
`(1, 2)`
`[1, 2]`
`some_string`

Example:

```xml
<my_tag>[1,2]</my_tag>
```

will be parsed to python:

```python
my_tag = [1, 2]
```

If a tag contains attributes and other tags as a content, it will became an python object. All values of the attributes will be passed as `kwargs` to `init()` of the objects.

### `<device>`

tag attributes:
- class - class of the device

Example:

```xml
<device class="MotorMockup">
  ...
</device>
```

#### `<username>`

Example:

```xml
<device class="MotorMockup">
  <username>Microdiff light</username>
</device>
```

#### `<channel>`

tag attributes:
- type - type of the channel eg. `exporter`, `tango` etc. 
- name - name of the channel passed to the contructor

tag content:
usually the same as "name" tag. will become the name of the attribute

Example:

```xml
<channel type="sardana" taurusname="bl13/eh/diff" name="backlightin" polling="events">BackLightIn</channel>
```

#### `<command>`
#### `<tangoname>`

It suggests that this device will use tango and `tango` channel protocol.