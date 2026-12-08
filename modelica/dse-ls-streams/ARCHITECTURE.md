<!--
SPDX-FileCopyrightText: 2026 Robert Bosch GmbH

SPDX-License-Identifier: Apache-2.0
-->

# DSE Layered Standard for Streams - Architecture

## Architecture

### Streams

What data models exchange, including its content and structure. Streams are described using FMI
variables and may be exchanged through the FMI variable interface or an FMI API bypass. For example,
a stream may contain network frames or a tensor.

| Definition method | Used | Comment |
| ----------------- | ---- | ------- |
| MIME type | Yes | Identifies the stream and its content. |
| Annotations | Yes | May describe the stream and its content. |
| Related variables | Yes | May provide stream metadata, such as a referenced MIME type. |

### Topology

How streams are connected to each other: point-to-point, bus, network, point of presence, and
other arrangements. Topology describes the connections, not the data format or exchange mechanism.

| Definition method | Used | Comment |
| ----------------- | ---- | ------- |
| MIME type | No | |
| Annotations | Yes | Describe the topology and stream connections. |
| Related variables | TBD | Use for topology configuration remains to be determined. |

### Binding

Associates a stream with a representation or system resource for exchange between FMI variables
and other system elements, including variables of other FMUs. The stream describes the data;
the binding describes how the representation or resource is used.

Examples:

* **Encoding** - Bind a binary stream to ASCII85 encoding for an FMI 2 String variable.
* **Network** - Bind a frame stream to a buffer exposed through an FMI Binary array.
* **GPU** - Bind a tensor stream to GPU-accessible memory.
* **FMI API Bypass** - Exchange data through a stream instead of FMI API calls, while preserving
  the relevant FMI semantics. The operations and semantics covered remain to be defined.

| Definition method | Used | Comment |
| ----------------- | ---- | ------- |
| MIME type | TBD | Use for bindings remains to be determined. |
| Annotations | Yes | Specify String encoding; other bindings remain to be defined. |
| Related variables | Yes | May provide configuration or implement the binding, e.g. an encoding, pointer, or frame array. |

### Model

A component that consumes, produces, or transforms data according to defined behaviour. For example,
a PDU Net RESTBus maps physical signals to network frames and back, and may provide scheduling and
network behaviour. Streams, topology, and bindings describe its exchange with other components.

| Definition method | Used | Comment |
| ----------------- | ---- | ------- |
| MIME type | TBD | Stream MIME types describe exchanged data; their role in model configuration is to be determined. |
| Annotations | Yes | Describe the model and associate its interfaces and configuration; may identify resource locations. |
| Related variables | Yes | May provide model parameters, signals, or configuration. |
| Resources | Yes | Configuration resources may describe signal-to-PDU/frame mappings and network configuration; their contents are outside the standard's scope. |

The structure and references for these declarations, including the scope of standardized model
behaviour, remain to be defined.

### Compatibility

Define which streams, topologies, bindings, and models can be used together. Details are to be
determined.

### Definition Methods

* **MIME types** identify stream content and may include parameters describing its format or
  structure. The supported types and parameters are to be defined.
* **Annotations** describe stream metadata, topology, bindings, and models. Their structure, names,
  and placement are to be defined.
* **Related variables** may provide metadata, configuration, or model data, or implement a binding.
  How they are associated with streams and models is to be defined.
* **Resources** may provide configuration such as signal mappings; their contents and formats are
  outside the standard's scope. The standard may define annotations identifying their locations.
* **Implementation-specific annotations** may extend these declarations with nested details.

## Applications

Applications are specific realisations of the general standard. An application may use more than
one of the four concepts and may use both annotations and MIME types.

### Inventory - Existing

This inventory assigns existing features to the four concepts as a starting point for
consolidation. Annotation names are shown without their existing namespaces; MIME fields are
parameters unless a complete MIME type is shown. Existing names and assignments are not yet
requirements of the consolidated standard.

#### Streams

| Realisation | Annotations | MIME type / fields | Origin |
| ----------- | ----------- | ------------------ | ------ |
| Binary codec selection | `codec-mimetype.vref`, `codec-mimetype.vname` | `codec`, `codec[-param]`; examples use `application/octet-stream` or `application/x-automotive-bus` and `schema` | Binary Codec |
| Frame stream | Via Binary Codec references | `application/x-automotive-bus`; `interface=stream`, `type=frame`, `schema`, `bus_id`, `node_id`, `interface_id` | Binary Codec / NCodec |
| PDU stream | `mimetype` | `application/x-automotive-bus`; `interface=stream`, `type=pdu`, `schema`, `ecu_id`, `cc_id`, `swc_id`, `name`, `model`, `mode`, `pwr`, `vcn`, `poca`, `pocb`, `loopback` | PDU Net / NCodec |
| Diagnostic stream | Via Binary Codec references where used | `application/x-automotive-bus`; `interface=diagnostic`, `type`, `node_id`, `swc_id`, `ecu_id`, `name`, `loopback` | NCodec |

#### Topology

| Realisation | Annotations | MIME type / fields | Origin |
| ----------- | ----------- | ------------------ | ------ |
| Bus topology | `bus_id` | Frame streams also use `bus_id`, `node_id`, `interface_id` | Bus Topology / NCodec |
| Network bus / embedded simulation | Not specified separately | Network and participant configuration may be carried by PDU MIME fields | PDU Net / NCodec |
| Point-to-point, point of presence | Not specified separately | PDU fields include `mode`, `vcn`, `poca`, `pocb` for FlexRay | PDU Net / NCodec |

#### Binding

| Realisation | Annotations | MIME type / fields | Origin |
| ----------- | ----------- | ------------------ | ------ |
| Binary-to-text | `encoding`, `vref`, `vname` | None specified | Binary-to-Text |
| PDU stream via String | `encoding`, `mimetype` | PDU stream MIME type | PDU Net |
| Sequential value references | No stream annotation specified; activation parameter `enableSequentialVR` | None specified | Sequential VR; applicability to streams to be determined |

#### Model

| Realisation | Annotations | MIME type / fields | Origin |
| ----------- | ----------- | ------------------ | ------ |
| PDU Net RESTBus | `mimetype`, `encoding` describe its stream interface; model-specific declarations to be defined | PDU MIME fields include `model`, `mode`, `pwr`, `vcn`, `poca`, `pocb` | PDU Net / NCodec |
| Bus models | Not specified separately | PDU MIME fields include `model` and `mode` | PDU Net / NCodec |

### Inventory - Future / Planned

These are candidates for future applications, not defined or committed features.

| Application | Concept | Annotations | MIME type / fields |
| ----------- | ------- | ----------- | ------------------ |
| Network frame buffer | Binding | To be defined | To be defined |
| GPU tensor access | Stream / Binding | To be defined | To be defined |
| FMI API bypass | Binding | To be defined | To be defined |

### Consolidation Decisions

* Resolve overlapping configuration, including `encoding` and the separate `vref` / `vname`
  references for MIME type and encoding.
* Decide how existing topology and model parameters embedded in MIME types relate to the new
  concept-specific annotations, including `bus_id`.
* Define migration and compatibility with existing names; distinguish existing fields from new
  proposals and implementation-specific configuration.
* Define the proposed network buffer, GPU, and FMI API bypass bindings and determine whether
  Sequential VR is in scope.

## Technical Foundation

The following conventions and examples are a proposed foundation. Annotation names, values, and
schema details are illustrative, not yet standard requirements.

Use XML Schema (XSD) to describe the XML structures. Declare elements, attributes, and their
types explicitly, including required and optional fields. The annotation payload and the
layered-standard manifest are separate structures. Resource contents remain outside the scope
of this standard.

### MIME Types

A MIME type consists of a media type followed by optional semicolon-separated parameters:

```text
application/x-automotive-bus; interface=stream; type=frame; schema=fbs; node_id=1
```

The following logical groups describe the roles of fields; they do not imply a nesting or ordering
in the MIME string. Existing field names and examples are retained from the inventory. Required
fields, supported values, and the final allocation between MIME types and annotations are to be
defined per application.

#### Media Type

| Media type | Description |
| ---------- | ----------- |
| `application/x-automotive-bus` | Identifies automotive bus or diagnostic content. |
| `application/octet-stream` | Identifies generic binary content. |

#### Identification

| Field | Description |
| ----- | ----------- |
| `node_id` | Identifies a network node. |
| `ecu_id` | Identifies an ECU. |
| `swc_id` | Identifies a software component. |
| `cc_id` | Identifies a communication controller. |
| `interface_id` | Identifies an interface associated with a node. |
| `name` | Supplies a name for the participant or interface, depending on the application. |

#### Encoder / Codec

| Field | Description |
| ----- | ----------- |
| `schema` | Selects the serialized representation, e.g. `fbs` for FlatBuffers. |
| `codec` | Selects a codec driver. |
| `codec[-param]` | Supplies optional codec-specific parameters. |

#### Schema Selection

| Field | Description |
| ----- | ----------- |
| `interface` | Selects an interface family, e.g. `stream` or `diagnostic`. |
| `type` | Selects a message type within the interface, e.g. `frame`, `pdu`, or `uds`. |

#### Network / Model Configuration

| Field | Description |
| ----- | ----------- |
| `bus_id` | Identifies a bus or virtual network. |
| `model` | Selects a network model, e.g. `flexray`. |
| `mode` | Selects a model operating mode, e.g. point of presence (`pop`). |
| `pwr` | Configures the model's power state. |
| `vcn` | Configures the FlexRay virtual communication network. |
| `poca` | Configures the FlexRay point of connection for channel A. |
| `pocb` | Configures the FlexRay point of connection for channel B. |
| `loopback` | Controls whether a participant receives its own messages. |

`schema=fbs` is an existing field for the FlatBuffers representation; it is distinct from selecting
the message type with `interface` and `type`. Binary-to-text encoding, such as ASCII85, is a
binding and is currently specified by annotation in the existing standards.

### Annotation Namespace

Use `com.github.boschglobal.dse.streams.<section>.<annotation>` as the logical annotation name,
where `<section>` is `stream`, `topology`, `binding`, or `model`. Nested names group related
properties, for example `binding.metadata.version`.

* FMI 2: use `com.github.boschglobal.dse.streams` as the `Tool` name and put the remaining name
  in an `Annotation` element within a `Streams` payload.
* FMI 3: use the full logical name as the `type` of an `Annotation`.

For example, the logical name `com.github.boschglobal.dse.streams.binding.metadata.version`
with value `1.0.0` is represented as follows within a variable's `Annotations` element:

**FMI 2**

```xml
<Tool name="com.github.boschglobal.dse.streams">
    <Streams>
        <Annotation name="binding.metadata.version">1.0.0</Annotation>
    </Streams>
</Tool>
```

**FMI 3**

```xml
<Annotation type="com.github.boschglobal.dse.streams.binding.metadata.version">1.0.0</Annotation>
```

These names are identifiers, not XML namespace URIs. The exact annotation names and the extension
mechanism remain to be defined.

### Model Description Examples

The snippets below illustrate the same declarations for an output stream. They are fragments for
`ModelVariables`, not complete model descriptions. The resource location and annotation fields
are examples, not defined requirements.

**FMI 2**

```xml
<ScalarVariable name="network_tx" valueReference="1" causality="output">
    <String/>
    <Annotations>
        <Tool name="com.github.boschglobal.dse.streams">
            <Streams>
                <Annotation name="stream.mimeType">application/x-automotive-bus; interface=stream; type=frame</Annotation>
                <Annotation name="topology.bus">vehicle</Annotation>
                <Annotation name="binding.encoding">ascii85</Annotation>
                <Annotation name="model.resource">pdu-net/config.xml</Annotation>
                <Annotation name="binding.metadata.version">1.0.0</Annotation>
            </Streams>
        </Tool>
    </Annotations>
</ScalarVariable>
```

**FMI 3**

```xml
<String name="network_tx" valueReference="1" causality="output">
    <Annotations>
        <Annotation type="com.github.boschglobal.dse.streams.stream.mimeType">application/x-automotive-bus; interface=stream; type=frame</Annotation>
        <Annotation type="com.github.boschglobal.dse.streams.topology.bus">vehicle</Annotation>
        <Annotation type="com.github.boschglobal.dse.streams.binding.encoding">ascii85</Annotation>
        <Annotation type="com.github.boschglobal.dse.streams.model.resource">pdu-net/config.xml</Annotation>
        <Annotation type="com.github.boschglobal.dse.streams.binding.metadata.version">1.0.0</Annotation>
    </Annotations>
</String>
```

For FMI 3 Binary variables, the native `mimeType` attribute may also describe stream content.
The relationship and precedence between native attributes, annotations, and related variables
remain to be specified.

### Schema Example

This example describes the FMI 2 `Streams` payload above. It does not validate the surrounding
FMI model description, FMI 3 annotations, annotation names or values, or referenced resources.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"
           elementFormDefault="qualified" attributeFormDefault="qualified">
    <xs:annotation>
        <xs:documentation source="https://github.com/boschglobal/dse.standards/blob/main/LICENSE">
            SPDX-FileCopyrightText: 2026 Robert Bosch GmbH
            SPDX-License-Identifier: Apache-2.0
            SPDX-PackageName: com.github.boschglobal.dse.streams
            SPDX-PackageSupplier: Robert Bosch GmbH
        </xs:documentation>
    </xs:annotation>

    <xs:element name="Streams">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="Annotation" minOccurs="0" maxOccurs="unbounded">
                    <xs:complexType>
                        <xs:simpleContent>
                            <xs:extension base="xs:string">
                                <xs:attribute name="name" type="xs:string" use="required"/>
                            </xs:extension>
                        </xs:simpleContent>
                    </xs:complexType>
                </xs:element>
            </xs:sequence>
        </xs:complexType>
    </xs:element>
</xs:schema>
```

The final schema must define supported declarations, related-variable references, and extension
points. Resource formats and implementation details remain outside its scope.

## FMI Layered Standard Integration

These guiding principles apply across streams, topologies, bindings, and models. Individual
realisations define their own details within the relevant concept.

* **Discovery** - Provide a layered-standard manifest identifying the standard and its version,
  using the FMI archive convention: `extra/com.github.boschglobal.dse.streams/fmi-ls-manifest.xml`.
* **Resource references** - Define how resource locations are declared and resolved, including
  relative paths and missing resources. Resource contents remain outside the standard's scope.
* **Versioning** - The manifest version identifies the version of this layered standard; the FMI
  version identifies the base FMI specification. A realisation may declare its own version using
  `<section>.metadata.version`, for example `binding.metadata.version`. Its format, applicability,
  and compatibility rules are to be defined.
* **Extensions** - Reserve `<section>.extension.<identifier>...` for implementation-specific
  details. Define how extension identifiers are assigned and unknown extensions are handled.
* **Optionality and compatibility** - Define common rules for optional declarations, defaults, and
  unsupported capabilities; each realisation specifies its own requirements. Distinguish unknown
  optional extensions from unsupported required capabilities.
