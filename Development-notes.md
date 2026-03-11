# Development with VSCode Editor

## In Unity

install package like below

<img width="471" height="326" alt="image" src="https://github.com/user-attachments/assets/17d9a755-40b0-41be-897f-ef1c210d3a55" />


regenerate .csproj

<img width="437" height="368" alt="image" src="https://github.com/user-attachments/assets/ea11c08b-47f7-4a6b-8332-ee4d8d078187" />

## In ubuntu(linux),

dotnet sdk => refer to [link](https://learn.microsoft.com/en-us/dotnet/core/install/linux-ubuntu-2204)                                

mono => refer to [link](https://www.mono-project.com/download/stable/#download-lin).

1. sudo apt install dotnet-sdk-8.0

1. sudo apt install mono-devel

## Extension for VScode

Install extension for Microsoft C#(ms-dotnettools.csharp)' in Extensions view.

specific version **1.24.4**


# SDFormat for C#(Unity)

## Overview
Mainly these are following the specification from http://sdformat.org/spec.
It is designed as 4-parts of modules. And those codes are not fully meet the specification yet.

## SDF Parser
It parses _.sdf_ files to retrieve each value from the elements. And separate the elements per class.
All parsing works begins from SDF.Root class.

## SDF Importer
SDF Importer generates hierarchical object tree 
- model -> link -> (visual/collision -> geometry ) / sensor 

There are two steps to import objects as a GameObject.
- ImportXXXXXX() and PostImportXXXXXX()
  - ex) ImportVisual() , PostImportVisual()

## SDF Implementation
Realize 3D objects on 3D world through Unity API.
It implements detail physical properties, visual objects from specific SDF parameters when it importing each SDF elements.

## SDF Plugins
It helps handling or post-process specific SDF elements like model, link or pose inside Unity GameObject.