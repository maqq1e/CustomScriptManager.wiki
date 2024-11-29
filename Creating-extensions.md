# Format of extension

For make addon access to your extension you should make sure you make correct format of your extensions.
    
    def do_something():
        --> your code <--

    class UsageOperator(bpy.types.Operator):
        bl_idname = "wm.usage_operator"
        bl_label = "Usage Operator"
    
        def execute(self, context):
            
            do_something()

            return {'FINISHED'}

    class UsagePanel(bpy.types.Panel):
        bl_label = "Usage Panel"
        bl_idname = "OBJECT_PT_usage_panel"
        bl_space_type = 'VIEW_3D'
        bl_region_type = 'UI'
        bl_category = 'Script Manager'
    
        def draw(self, context):
            layout = self.layout
            layout.label(text="Usage label!")
            layout.operator(HelloWorldOperator.bl_idname)
            
            --> your code <--

    register():
        bpy.types.Scene.TEST_StringProperty = bpy.props.StringProperty()

    unregister():
        del bpy.types.Scene.TEST_StringProperty

In your extensions hierarchy you must have:
- highly recommended use **Script Manager** category for panel class
- make sure use in unregister function only one-line instructions. There is stil no support for global variables and methods.

# Limitations

## Local scope

`unregister` method can't be use for call global functions/methods/variables, because there is local scope for this method inside addon.

    def unregister():
        do_something() # You can't do this :(

## Classes and methods

Addon support automatically register all Panels and Operator classes. But there is no auto load for any other type of classes. Same thing and for properties registration
But you can use `register()` and `unregister()` global functions to registrate any properties and classes you want. Just do not forget make sure you delete and unregistrate all properties and classes (you can ignore Panels and Operators classes because they are automatically load and unload from blender).

## Entry point

There is no requirement for creating all your code inside classes methods. You can freely delegate your script logic by separate functions.

## Naming

There is no requirement for specific naming your classes. You can freely name it as like as you want.
 