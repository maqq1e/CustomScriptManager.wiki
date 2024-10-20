# Format of extension

For make addon access to your extension you should make sure you make correct format of your extensions.

    class UsageOperator(bpy.types.Operator):
        bl_idname = "wm.usage_operator"
        bl_label = "Usage Operator"
    
        def execute(self, context):
            
            --> your code <--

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

        

In your extensions hierarchy you must have:
- only panel and operator classes
- highly recommended use **Script Manager** category for panel class

# Limitations

## Entry point

There is no requirement for creating all your code inside classes methods. You can freely delegate your script logic by separate functions.

## Naming

There is no requirement for specific naming your classes. You can freely name it as like as you want.
 