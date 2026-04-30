## `widgets/` 
> Contains reusable UI components used across multiple screens, so they're built once and never duplicated

#### `auth_form.dart`
Reusable login/register form widget by both **LoginScreen** and **RegisterScreen**. Accepts *title*, *submitLabel*, *onSubmit*, *onSwitch*, *switchLabel*, and *showForgotPassword* parameters. 


#### `body_map_widget.dart`
Display a grid of tappable body area chip (12 areas). Used in the Pain block questionnaire. Accepts *selectArea* and *onAreaSelected* callback. 


#### `tags_selector_widget.dart`
Multi-select ship row. Used for pain characteristics and tag-type custom questions. Accepts *options*, *selrcted*, and *onChanged* callback. 