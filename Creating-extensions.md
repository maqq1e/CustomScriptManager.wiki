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
        bpy.utils.register_class(UsagePanel)
        bpy.utils.register_class(UsageOperator)

    unregister():
        del bpy.types.Scene.TEST_StringProperty
        bpy.utils.unregister_class(UsagePanel)
        bpy.utils.unregister_class(UsageOperator)

In your extensions hierarchy you must have:
- highly recommended use **Script Manager** category for panel class

# Limitations
- There is no specific limitation. You can easily register and unregister any classes and properties you want.

## Entry point

There is no requirement for creating all your code inside classes methods. You can freely delegate your script logic by separate functions.

## Naming

There is no requirement for specific naming your classes. You can freely name it as like as you want.
 