### OPBOOLEAN UNIONS
#### https://forum.onshape.com/discussion/8908/opboolean-unions

FeatureScript 1063;
import(path : "onshape/std/geometry.fs", version : "1063.0");

annotation { "Feature Type Name" : "Build_Slot" }
export const slot = defineFeature(function(context is Context, id is Id, definition is map)
    precondition
    {
        annotation { "Name" : "Build path", "Filter" : EntityType.EDGE, "MaxNumberOfPicks" : 100}
        definition.slotPath is Query;
        
        annotation { "Name" : "Part to build", "Filter" : EntityType.BODY && BodyType.SOLID, "MaxNumberOfPicks" : 1 }
        definition.partToBuild is Query;
        
        annotation { "Name" : "Width" }
        isLength(definition.width, LENGTH_BOUNDS);
        /*
        annotation { "Merge" : "Part to build", "Filter" : EntityType.BODY && BodyType.SOLID, "MaxNumberOfPicks" : 1 }
        definition.partToMerge is Query;
        */
        // Define the parameters of the feature type
        
    }
    {
        /*
        extrude(context, id + "extrude1", {
                "entities" : qSketchRegion(id + "sketch1"),
                "endBound" : BoundingType.BLIND,
                "depth" : 20 * millimeter
        });
        */
        extrude(context, id + "extrude1", {
                "entities" : definition.slotPath,
                "endBound" : BoundingType.BLIND,
                "depth" : 100 * millimeter
        });
        /*
        opExtrude(context, id + "extrude1", {
                "entities" : definition.slotPath,
                "direction" : evOwnerSketchPlane(context, {"entity" : definition.slotPath}).normal,
                //"targets" : definition.partToBuild,
                "endBound" : BoundingType.BLIND,
                "endDeph" : 100 * millimeter
                //"startBound" : BoundingType.THROUGH_ALL,
                //"operationType" : BooleanOperationType.SUBTRACTION
                //"endBound" : BoundingType.SYMMETRIC,
                //"endDepth" : 100 * millimeter
        });
        */
        opThicken(context, id + "thicken1", {
                "entities" : qCreatedBy(id + "extrude1", EntityType.BODY),
                "thickness1" : definition.width / 2,
                "thickness2" : definition.width / 2 
        });
        
        opDeleteBodies(context, id + "delete1", {
                "entities" : qCreatedBy(id + "extrude1", EntityType.BODY)
        });
        
        opBoolean(context, id + "boolean1", {
                "tools" : qCreatedBy(id + "thicken1", EntityType.BODY),
                /*
                "tools": qUnion([
                    qCreatedBy(id + "extrude1", EntityType.BODY),
                    qCreatedBy(id + "thicken1", EntityType.BODY)
                    ]),                                //unknow probleam
                */
                "targets" : definition.partToBuild,                               //successful
                
                "operationType" : BooleanOperationType.UNION,
                
                "targetsAndToolsNeedGrouping" : true                              //successful
        });
        
    });
    /*
    {
        // Define the function's action
    });
    */
