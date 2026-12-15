# TecResource_Load

- **Address:** `0x1403BA95C`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `__int64 __fastcall TecResource_Load(ResourceHandle *res)`
- **Callers:** resource-type callback (vtable slot 0x140720538; one data xref)
- **Callees:** TecFile_Parse, ResourceHandle_FreeData, sub_140026BD4 (error log helper)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Resource callback of a .tec file: parses the loaded bytes into the ShaderTechnique embedded at resource +96, releases the loaded file data and reports success or the parse error.

## Behavior

- V: calls TecFile_Parse(res +96, res->data) and then ResourceHandle_FreeData(res) on both paths, so the loaded file bytes are released whether the parse succeeded or failed.
- V: TecFile_Parse returns 1 on success; this callback then returns 0. On a parse failure it logs through sub_140026BD4 and returns 0x9608000D.
- V: the technique object is embedded in the resource object at +96; the parser's owned metadata copy is what survives after the file bytes are freed.

## State touched

- Calls: [TecFile_Parse](TecFile_Parse.md), [ResourceHandle_FreeData](ResourceHandle_FreeData.md)

## Notes

The name is ours (IDB: sub_1403BA95C until applied). The callback shape is the resource loader's: the loader passes the resource object; +56 is the loaded data pointer the parser reads.

## Open questions

? what the resource object's fields before +96 are (the loader fills them; only +56 and +96 are read here).
