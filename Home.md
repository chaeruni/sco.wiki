Welcome to the sco wiki!
`begin`
`> start;`
`> end`

***
```python
def can_build(env, platform):
    return True


def configure(env):
    pass


def get_doc_classes():
    return [
        "VisualScriptBasicTypeConstant",
        "VisualScriptBuiltinFunc",
        "VisualScriptClassConstant",
        "VisualScriptComposeArray",
        "VisualScriptCondition",
        "VisualScriptConstant",
        "VisualScriptConstructor",
        "VisualScriptCustomNode",
        "VisualScriptCustomNodes",
        "VisualScriptDeconstruct",
        "VisualScriptEditor",
        "VisualScriptEmitSignal",
        "VisualScriptEngineSingleton",
        "VisualScriptExpression",
        "VisualScriptFunctionCall",
        "VisualScriptFunctionState",
        "VisualScriptFunction",
        "VisualScriptGlobalConstant",
        "VisualScriptIndexGet",
        "VisualScriptIndexSet",
        "VisualScriptInputAction",
        "VisualScriptIterator",
        "VisualScriptLists",
        "VisualScriptLocalVarSet",
        "VisualScriptLocalVar",
        "VisualScriptMathConstant",
        "VisualScriptNode",
        "VisualScriptOperator",
        "VisualScriptPreload",
        "VisualScriptPropertyGet",
        "VisualScriptPropertySet",
        "VisualScriptResourcePath",
        "VisualScriptReturn",
        "VisualScriptSceneNode",
        "VisualScriptSceneTree",
        "VisualScriptSelect",
        "VisualScriptSelf",
        "VisualScriptSequence",
        "VisualScriptSubCall",
        "VisualScriptSwitch",
        "VisualScriptTypeCast",
        "VisualScriptVariableGet",
        "VisualScriptVariableSet",
        "VisualScriptWhile",
        "VisualScript",
        "VisualScriptYieldSignal",
        "VisualScriptYield",
    ]


def get_doc_path():
    return "doc_classes"
```

***
```topojson
{
  "type": "Topology",
  "transform": {
    "scale": [0.0005000500050005, 0.00010001000100010001],
    "translate": [100, 0]
  },
  "objects": {
    "example": {
      "type": "GeometryCollection",
      "geometries": [
        {
          "type": "Point",
          "properties": {"prop0": "value0"},
          "coordinates": [4000, 5000]
        },
        {
          "type": "LineString",
          "properties": {"prop0": "value0", "prop1": 0},
          "arcs": [0]
        },
        {
          "type": "Polygon",
          "properties": {"prop0": "value0",
            "prop1": {"this": "that"}
          },
          "arcs": [[1]]
        }
      ]
    }
  },
  "arcs": [[[4000, 0], [1999, 9999], [2000, -9999], [2000, 9999]],[[0, 0], [0, 9999], [2000, 0], [0, -9999], [-2000, 0]]]
}
```

```stl
solid cube_corner
  facet normal 0.0 -1.0 0.0
    outer loop
      vertex 0.0 0.0 0.0
      vertex 1.0 0.0 0.0
      vertex 0.0 0.0 1.0
    endloop
  endfacet
  facet normal 0.0 0.0 -1.0
    outer loop
      vertex 0.0 0.0 0.0
      vertex 0.0 1.0 0.0
      vertex 1.0 0.0 0.0
    endloop
  endfacet
  facet normal -1.0 0.0 0.0
    outer loop
      vertex 0.0 0.0 0.0
      vertex 0.0 0.0 1.0
      vertex 0.0 1.0 0.0
    endloop
  endfacet
  facet normal 0.577 0.577 0.577
    outer loop
      vertex 1.0 0.0 0.0
      vertex 0.0 1.0 0.0
      vertex 0.0 0.0 1.0
    endloop
  endfacet
endsolid
```

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```