widgets library

The Flutter widgets framework.

To use, import package:flutter/widgets.dart.

See also:

    [flutter.dev/widgets](https://flutter.dev/widgets/) for a catalog of commonly-used Flutter widgets.

Classes

[AbsorbPointer](https://api.flutter.dev/flutter/widgets/AbsorbPointer-class.html)
    A widget that absorbs pointers during hit testing. 
[Accumulator](https://api.flutter.dev/flutter/painting/Accumulator-class.html)
    Mutable wrapper of an integer that can be passed by reference to track a value across a recursive stack. 
[Action](https://api.flutter.dev/flutter/widgets/Action-class.html)<T extends [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html)>
    Base class for an action or command to be performed. 
[ActionDispatcher](https://api.flutter.dev/flutter/widgets/ActionDispatcher-class.html)
    An action dispatcher that invokes the actions given to it. 
[ActionListener](https://api.flutter.dev/flutter/widgets/ActionListener-class.html)
    A helper widget for making sure that listeners on an action are removed properly. 
[Actions](https://api.flutter.dev/flutter/widgets/Actions-class.html)
    A widget that maps [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html)s to [Action](https://api.flutter.dev/flutter/widgets/Action-class.html)s to be used by its descendants when invoking an [Action](https://api.flutter.dev/flutter/widgets/Action-class.html). 
[ActivateAction](https://api.flutter.dev/flutter/widgets/ActivateAction-class.html)
    An [Action](https://api.flutter.dev/flutter/widgets/Action-class.html) that activates the currently focused control. 
[ActivateIntent](https://api.flutter.dev/flutter/widgets/ActivateIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) that activates the currently focused control. 
[Align](https://api.flutter.dev/flutter/widgets/Align-class.html)
    A widget that aligns its child within itself and optionally sizes itself based on the child's size. 
[Alignment](https://api.flutter.dev/flutter/painting/Alignment-class.html)
    A point within a rectangle. 
[AlignmentDirectional](https://api.flutter.dev/flutter/painting/AlignmentDirectional-class.html)
    An offset that's expressed as a fraction of a [Size](https://api.flutter.dev/flutter/dart-ui/Size-class.html), but whose horizontal component is dependent on the writing direction. 
[AlignmentGeometry](https://api.flutter.dev/flutter/painting/AlignmentGeometry-class.html)
    Base class for [Alignment](https://api.flutter.dev/flutter/painting/Alignment-class.html) that allows for text-direction aware resolution. 
[AlignmentGeometryTween](https://api.flutter.dev/flutter/rendering/AlignmentGeometryTween-class.html)
    An interpolation between two [AlignmentGeometry](https://api.flutter.dev/flutter/painting/AlignmentGeometry-class.html). 
[AlignmentTween](https://api.flutter.dev/flutter/rendering/AlignmentTween-class.html)
    An interpolation between two alignments. 
[AlignTransition](https://api.flutter.dev/flutter/widgets/AlignTransition-class.html)
    Animated version of an [Align](https://api.flutter.dev/flutter/widgets/Align-class.html) that animates its [Align.alignment](https://api.flutter.dev/flutter/widgets/Align/alignment.html) property. 
[AlwaysScrollableScrollPhysics](https://api.flutter.dev/flutter/widgets/AlwaysScrollableScrollPhysics-class.html)
    Scroll physics that always lets the user scroll. 
[AlwaysStoppedAnimation](https://api.flutter.dev/flutter/animation/AlwaysStoppedAnimation-class.html)<T>
    An animation that is always stopped at a given value. 
[AndroidView](https://api.flutter.dev/flutter/widgets/AndroidView-class.html)
    Embeds an Android view in the Widget hierarchy. 
[AndroidViewSurface](https://api.flutter.dev/flutter/widgets/AndroidViewSurface-class.html)
    Integrates an Android view with Flutter's compositor, touch, and semantics subsystems. 
[Animatable](https://api.flutter.dev/flutter/animation/Animatable-class.html)<T>
    An object that can produce a value of type T given an [Animation<double>](https://api.flutter.dev/flutter/animation/Animation-class.html) as input. 
[AnimatedAlign](https://api.flutter.dev/flutter/widgets/AnimatedAlign-class.html)
    Animated version of [Align](https://api.flutter.dev/flutter/widgets/Align-class.html) which automatically transitions the child's position over a given duration whenever the given [alignment](https://api.flutter.dev/flutter/widgets/AnimatedAlign/alignment.html) changes. 
[AnimatedBuilder](https://api.flutter.dev/flutter/widgets/AnimatedBuilder-class.html)
    A general-purpose widget for building animations. 
[AnimatedContainer](https://api.flutter.dev/flutter/widgets/AnimatedContainer-class.html)
    Animated version of [Container](https://api.flutter.dev/flutter/widgets/Container-class.html) that gradually changes its values over a period of time. 
[AnimatedCrossFade](https://api.flutter.dev/flutter/widgets/AnimatedCrossFade-class.html)
    A widget that cross-fades between two given children and animates itself between their sizes. 
[AnimatedDefaultTextStyle](https://api.flutter.dev/flutter/widgets/AnimatedDefaultTextStyle-class.html)
    Animated version of [DefaultTextStyle](https://api.flutter.dev/flutter/widgets/DefaultTextStyle-class.html) which automatically transitions the default text style (the text style to apply to descendant [Text](https://api.flutter.dev/flutter/widgets/Text-class.html) widgets without explicit style) over a given duration whenever the given style changes. 
[AnimatedFractionallySizedBox](https://api.flutter.dev/flutter/widgets/AnimatedFractionallySizedBox-class.html)
    Animated version of [FractionallySizedBox](https://api.flutter.dev/flutter/widgets/FractionallySizedBox-class.html) which automatically transitions the child's size over a given duration whenever the given [widthFactor](https://api.flutter.dev/flutter/widgets/AnimatedFractionallySizedBox/widthFactor.html) or [heightFactor](https://api.flutter.dev/flutter/widgets/AnimatedFractionallySizedBox/heightFactor.html) changes, as well as the position whenever the given [alignment](https://api.flutter.dev/flutter/widgets/AnimatedFractionallySizedBox/alignment.html) changes. 
[AnimatedGrid](https://api.flutter.dev/flutter/widgets/AnimatedGrid-class.html)
    A scrolling container that animates items when they are inserted into or removed from a grid. in a grid. 
[AnimatedGridState](https://api.flutter.dev/flutter/widgets/AnimatedGridState-class.html)
    The [State](https://api.flutter.dev/flutter/widgets/State-class.html) for an [AnimatedGrid](https://api.flutter.dev/flutter/widgets/AnimatedGrid-class.html) that animates items when they are inserted or removed. 
[AnimatedList](https://api.flutter.dev/flutter/widgets/AnimatedList-class.html)
    A scrolling container that animates items when they are inserted or removed. 
[AnimatedListState](https://api.flutter.dev/flutter/widgets/AnimatedListState-class.html)
    The [AnimatedListState](https://api.flutter.dev/flutter/widgets/AnimatedListState-class.html) for [AnimatedList](https://api.flutter.dev/flutter/widgets/AnimatedList-class.html), a scrolling list container that animates items when they are inserted or removed. 
[AnimatedModalBarrier](https://api.flutter.dev/flutter/widgets/AnimatedModalBarrier-class.html)
    A widget that prevents the user from interacting with widgets behind itself, and can be configured with an animated color value. 
[AnimatedOpacity](https://api.flutter.dev/flutter/widgets/AnimatedOpacity-class.html)
    Animated version of [Opacity](https://api.flutter.dev/flutter/widgets/Opacity-class.html) which automatically transitions the child's opacity over a given duration whenever the given opacity changes. 
[AnimatedPadding](https://api.flutter.dev/flutter/widgets/AnimatedPadding-class.html)
    Animated version of [Padding](https://api.flutter.dev/flutter/widgets/Padding-class.html) which automatically transitions the indentation over a given duration whenever the given inset changes. 
[AnimatedPhysicalModel](https://api.flutter.dev/flutter/widgets/AnimatedPhysicalModel-class.html)
    Animated version of [PhysicalModel](https://api.flutter.dev/flutter/widgets/PhysicalModel-class.html). 
[AnimatedPositioned](https://api.flutter.dev/flutter/widgets/AnimatedPositioned-class.html)
    Animated version of [Positioned](https://api.flutter.dev/flutter/widgets/Positioned-class.html) which automatically transitions the child's position over a given duration whenever the given position changes. 
[AnimatedPositionedDirectional](https://api.flutter.dev/flutter/widgets/AnimatedPositionedDirectional-class.html)
    Animated version of [PositionedDirectional](https://api.flutter.dev/flutter/widgets/PositionedDirectional-class.html) which automatically transitions the child's position over a given duration whenever the given position changes. 
[AnimatedRotation](https://api.flutter.dev/flutter/widgets/AnimatedRotation-class.html)
    Animated version of [Transform.rotate](https://api.flutter.dev/flutter/widgets/Transform/Transform.rotate.html) which automatically transitions the child's rotation over a given duration whenever the given rotation changes. 
[AnimatedScale](https://api.flutter.dev/flutter/widgets/AnimatedScale-class.html)
    Animated version of [Transform.scale](https://api.flutter.dev/flutter/widgets/Transform/Transform.scale.html) which automatically transitions the child's scale over a given duration whenever the given scale changes. 
[AnimatedSize](https://api.flutter.dev/flutter/widgets/AnimatedSize-class.html)
    Animated widget that automatically transitions its size over a given duration whenever the given child's size changes. 
[AnimatedSlide](https://api.flutter.dev/flutter/widgets/AnimatedSlide-class.html)
    Widget which automatically transitions the child's offset relative to its normal position whenever the given offset changes. 
[AnimatedSwitcher](https://api.flutter.dev/flutter/widgets/AnimatedSwitcher-class.html)
    A widget that by default does a cross-fade between a new widget and the widget previously set on the [AnimatedSwitcher](https://api.flutter.dev/flutter/widgets/AnimatedSwitcher-class.html) as a child. 
[AnimatedWidget](https://api.flutter.dev/flutter/widgets/AnimatedWidget-class.html)
    A widget that rebuilds when the given [Listenable](https://api.flutter.dev/flutter/foundation/Listenable-class.html) changes value. 
[AnimatedWidgetBaseState](https://api.flutter.dev/flutter/widgets/AnimatedWidgetBaseState-class.html)<T extends [ImplicitlyAnimatedWidget](https://api.flutter.dev/flutter/widgets/ImplicitlyAnimatedWidget-class.html)>
    A base class for widgets with implicit animations that need to rebuild their widget tree as the animation runs. 
[Animation](https://api.flutter.dev/flutter/animation/Animation-class.html)<T>
    An animation with a value of type T. 
[AnimationController](https://api.flutter.dev/flutter/animation/AnimationController-class.html)
    A controller for an animation. 
[AnimationMax](https://api.flutter.dev/flutter/animation/AnimationMax-class.html)<T extends [num](https://api.flutter.dev/flutter/dart-core/num-class.html)>
    An animation that tracks the maximum of two other animations. 
[AnimationMean](https://api.flutter.dev/flutter/animation/AnimationMean-class.html)
    An animation of [double](https://api.flutter.dev/flutter/dart-core/double-class.html)s that tracks the mean of two other animations. 
[AnimationMin](https://api.flutter.dev/flutter/animation/AnimationMin-class.html)<T extends [num](https://api.flutter.dev/flutter/dart-core/num-class.html)>
    An animation that tracks the minimum of two other animations. 
[AnnotatedRegion](https://api.flutter.dev/flutter/widgets/AnnotatedRegion-class.html)<T extends [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)>
    Annotates a region of the layer tree with a value. 
[AspectRatio](https://api.flutter.dev/flutter/widgets/AspectRatio-class.html)
    A widget that attempts to size the child to a specific aspect ratio. 
[AssetBundle](https://api.flutter.dev/flutter/services/AssetBundle-class.html)
    A collection of resources used by the application. 
[AssetBundleImageKey](https://api.flutter.dev/flutter/painting/AssetBundleImageKey-class.html)
    Key for the image obtained by an [AssetImage](https://api.flutter.dev/flutter/painting/AssetImage-class.html) or [ExactAssetImage](https://api.flutter.dev/flutter/painting/ExactAssetImage-class.html). 
[AssetBundleImageProvider](https://api.flutter.dev/flutter/painting/AssetBundleImageProvider-class.html)
    A subclass of [ImageProvider](https://api.flutter.dev/flutter/painting/ImageProvider-class.html) that knows about [AssetBundle](https://api.flutter.dev/flutter/services/AssetBundle-class.html)s. 
[AssetImage](https://api.flutter.dev/flutter/painting/AssetImage-class.html)
    Fetches an image from an [AssetBundle](https://api.flutter.dev/flutter/services/AssetBundle-class.html), having determined the exact image to use based on the context. 
[AsyncSnapshot](https://api.flutter.dev/flutter/widgets/AsyncSnapshot-class.html)<T>
    Immutable representation of the most recent interaction with an asynchronous computation. 
[AutocompleteHighlightedOption](https://api.flutter.dev/flutter/widgets/AutocompleteHighlightedOption-class.html)
    An inherited widget used to indicate which autocomplete option should be highlighted for keyboard navigation. 
[AutocompleteNextOptionIntent](https://api.flutter.dev/flutter/widgets/AutocompleteNextOptionIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) to highlight the next option in the autocomplete list. 
[AutocompletePreviousOptionIntent](https://api.flutter.dev/flutter/widgets/AutocompletePreviousOptionIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) to highlight the previous option in the autocomplete list. 
[AutofillGroup](https://api.flutter.dev/flutter/widgets/AutofillGroup-class.html)
    An [AutofillScope](https://api.flutter.dev/flutter/services/AutofillScope-class.html) widget that groups [AutofillClient](https://api.flutter.dev/flutter/services/AutofillClient-class.html)s together. 
[AutofillGroupState](https://api.flutter.dev/flutter/widgets/AutofillGroupState-class.html)
    State associated with an [AutofillGroup](https://api.flutter.dev/flutter/widgets/AutofillGroup-class.html) widget. 
[AutofillHints](https://api.flutter.dev/flutter/services/AutofillHints-class.html)
    A collection of commonly used autofill hint strings on different platforms. 
[AutomaticKeepAlive](https://api.flutter.dev/flutter/widgets/AutomaticKeepAlive-class.html)
    Allows subtrees to request to be kept alive in lazy lists. 
[AutomaticNotchedShape](https://api.flutter.dev/flutter/painting/AutomaticNotchedShape-class.html)
    A [NotchedShape](https://api.flutter.dev/flutter/painting/NotchedShape-class.html) created from [ShapeBorder](https://api.flutter.dev/flutter/painting/ShapeBorder-class.html)s. 
[BackButtonDispatcher](https://api.flutter.dev/flutter/widgets/BackButtonDispatcher-class.html)
    Report to a [Router](https://api.flutter.dev/flutter/widgets/Router-class.html) when the user taps the back button on platforms that support back buttons (such as Android). 
[BackButtonListener](https://api.flutter.dev/flutter/widgets/BackButtonListener-class.html)
    A convenience widget that registers a callback for when the back button is pressed. 
[BackdropFilter](https://api.flutter.dev/flutter/widgets/BackdropFilter-class.html)
    A widget that applies a filter to the existing painted content and then paints [child](https://api.flutter.dev/flutter/widgets/SingleChildRenderObjectWidget/child.html). 
[BallisticScrollActivity](https://api.flutter.dev/flutter/widgets/BallisticScrollActivity-class.html)
    An activity that animates a scroll view based on a physics [Simulation](https://api.flutter.dev/flutter/physics/Simulation-class.html). 
[Banner](https://api.flutter.dev/flutter/widgets/Banner-class.html)
    Displays a diagonal message above the corner of another widget. 
[BannerPainter](https://api.flutter.dev/flutter/widgets/BannerPainter-class.html)
    Paints a [Banner](https://api.flutter.dev/flutter/widgets/Banner-class.html). 
[Baseline](https://api.flutter.dev/flutter/widgets/Baseline-class.html)
    A widget that positions its child according to the child's baseline. 
[BaseTapAndDragGestureRecognizer](https://api.flutter.dev/flutter/widgets/BaseTapAndDragGestureRecognizer-class.html)
    A base class for gesture recognizers that recognize taps and movements. 
[BeveledRectangleBorder](https://api.flutter.dev/flutter/painting/BeveledRectangleBorder-class.html)
    A rectangular border with flattened or "beveled" corners. 
[BlockSemantics](https://api.flutter.dev/flutter/widgets/BlockSemantics-class.html)
    A widget that drops the semantics of all widget that were painted before it in the same semantic container. 
[Border](https://api.flutter.dev/flutter/painting/Border-class.html)
    A border of a box, comprised of four sides: top, right, bottom, left. 
[BorderDirectional](https://api.flutter.dev/flutter/painting/BorderDirectional-class.html)
    A border of a box, comprised of four sides, the lateral sides of which flip over based on the reading direction. 
[BorderRadius](https://api.flutter.dev/flutter/painting/BorderRadius-class.html)
    An immutable set of radii for each corner of a rectangle. 
[BorderRadiusDirectional](https://api.flutter.dev/flutter/painting/BorderRadiusDirectional-class.html)
    An immutable set of radii for each corner of a rectangle, but with the corners specified in a manner dependent on the writing direction. 
[BorderRadiusGeometry](https://api.flutter.dev/flutter/painting/BorderRadiusGeometry-class.html)
    Base class for [BorderRadius](https://api.flutter.dev/flutter/painting/BorderRadius-class.html) that allows for text-direction aware resolution. 
[BorderRadiusTween](https://api.flutter.dev/flutter/widgets/BorderRadiusTween-class.html)
    An interpolation between two [BorderRadius](https://api.flutter.dev/flutter/painting/BorderRadius-class.html)s. 
[BorderSide](https://api.flutter.dev/flutter/painting/BorderSide-class.html)
    A side of a border of a box. 
[BorderTween](https://api.flutter.dev/flutter/widgets/BorderTween-class.html)
    An interpolation between two [Border](https://api.flutter.dev/flutter/painting/Border-class.html)s. 
[BottomNavigationBarItem](https://api.flutter.dev/flutter/widgets/BottomNavigationBarItem-class.html)
    An interactive button within either material's [BottomNavigationBar](https://api.flutter.dev/flutter/material/BottomNavigationBar-class.html) or the iOS themed [CupertinoTabBar](https://api.flutter.dev/flutter/cupertino/CupertinoTabBar-class.html) with an icon and title. 
[BouncingScrollPhysics](https://api.flutter.dev/flutter/widgets/BouncingScrollPhysics-class.html)
    Scroll physics for environments that allow the scroll offset to go beyond the bounds of the content, but then bounce the content back to the edge of those bounds. 
[BouncingScrollSimulation](https://api.flutter.dev/flutter/widgets/BouncingScrollSimulation-class.html)
    An implementation of scroll physics that matches iOS. 
[BoxBorder](https://api.flutter.dev/flutter/painting/BoxBorder-class.html)
    Base class for box borders that can paint as rectangles, circles, or rounded rectangles. 
[BoxConstraints](https://api.flutter.dev/flutter/rendering/BoxConstraints-class.html)
    Immutable layout constraints for [RenderBox](https://api.flutter.dev/flutter/rendering/RenderBox-class.html) layout. 
[BoxConstraintsTween](https://api.flutter.dev/flutter/widgets/BoxConstraintsTween-class.html)
    An interpolation between two [BoxConstraints](https://api.flutter.dev/flutter/rendering/BoxConstraints-class.html). 
[BoxDecoration](https://api.flutter.dev/flutter/painting/BoxDecoration-class.html)
    An immutable description of how to paint a box. 
[BoxPainter](https://api.flutter.dev/flutter/painting/BoxPainter-class.html)
    A stateful class that can paint a particular [Decoration](https://api.flutter.dev/flutter/painting/Decoration-class.html). 
[BoxScrollView](https://api.flutter.dev/flutter/widgets/BoxScrollView-class.html)
    A [ScrollView](https://api.flutter.dev/flutter/widgets/ScrollView-class.html) that uses a single child layout model. 
[BoxShadow](https://api.flutter.dev/flutter/painting/BoxShadow-class.html)
    A shadow cast by a box. 
[BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html)
    A handle to the location of a widget in the widget tree. 
[Builder](https://api.flutter.dev/flutter/widgets/Builder-class.html)
    A stateless utility widget whose [build](https://api.flutter.dev/flutter/widgets/Builder/build.html) method uses its [builder](https://api.flutter.dev/flutter/widgets/Builder/builder.html) callback to create the widget's child. 
[BuildOwner](https://api.flutter.dev/flutter/widgets/BuildOwner-class.html)
    Manager class for the widgets framework. 
[ButtonActivateIntent](https://api.flutter.dev/flutter/widgets/ButtonActivateIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) that activates the currently focused button. 
[CallbackAction](https://api.flutter.dev/flutter/widgets/CallbackAction-class.html)<T extends [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html)>
    An [Action](https://api.flutter.dev/flutter/widgets/Action-class.html) that takes a callback in order to configure it without having to create an explicit [Action](https://api.flutter.dev/flutter/widgets/Action-class.html) subclass just to call a callback. 
[CallbackShortcuts](https://api.flutter.dev/flutter/widgets/CallbackShortcuts-class.html)
    A widget that binds key combinations to specific callbacks. 
[Canvas](https://api.flutter.dev/flutter/dart-ui/Canvas-class.html)
    An interface for recording graphical operations. 
[CapturedThemes](https://api.flutter.dev/flutter/widgets/CapturedThemes-class.html)
    Stores a list of captured [InheritedTheme](https://api.flutter.dev/flutter/widgets/InheritedTheme-class.html)s that can be wrapped around a child [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html). 
[CatmullRomCurve](https://api.flutter.dev/flutter/animation/CatmullRomCurve-class.html)
    An animation easing curve that passes smoothly through the given control points using a centripetal Catmull-Rom spline. 
[CatmullRomSpline](https://api.flutter.dev/flutter/animation/CatmullRomSpline-class.html)
    A 2D spline that passes smoothly through the given control points using a centripetal Catmull-Rom spline. 
[Center](https://api.flutter.dev/flutter/widgets/Center-class.html)
    A widget that centers its child within itself. 
[ChangeNotifier](https://api.flutter.dev/flutter/foundation/ChangeNotifier-class.html)
    A class that can be extended or mixed in that provides a change notification API using [VoidCallback](https://api.flutter.dev/flutter/dart-ui/VoidCallback.html) for notifications. 
[CharacterActivator](https://api.flutter.dev/flutter/widgets/CharacterActivator-class.html)
    A shortcut combination that is triggered by a key event that produces a specific character. 
[CharacterRange](https://api.flutter.dev/flutter/characters/CharacterRange-class.html)
    A range of characters of a [Characters](https://api.flutter.dev/flutter/characters/Characters-class.html). 
[Characters](https://api.flutter.dev/flutter/characters/Characters-class.html)
    The characters of a string. 
[CheckedModeBanner](https://api.flutter.dev/flutter/widgets/CheckedModeBanner-class.html)
    Displays a [Banner](https://api.flutter.dev/flutter/widgets/Banner-class.html) saying "DEBUG" when running in debug mode. [MaterialApp](https://api.flutter.dev/flutter/material/MaterialApp-class.html) builds one of these by default. 
[ChildBackButtonDispatcher](https://api.flutter.dev/flutter/widgets/ChildBackButtonDispatcher-class.html)
    A variant of [BackButtonDispatcher](https://api.flutter.dev/flutter/widgets/BackButtonDispatcher-class.html) which listens to notifications from a parent back button dispatcher, and can take priority from its parent for the handling of such notifications. 
[CircleBorder](https://api.flutter.dev/flutter/painting/CircleBorder-class.html)
    A border that fits a circle within the available space. 
[CircularNotchedRectangle](https://api.flutter.dev/flutter/painting/CircularNotchedRectangle-class.html)
    A rectangle with a smooth circular notch. 
[ClampingScrollPhysics](https://api.flutter.dev/flutter/widgets/ClampingScrollPhysics-class.html)
    Scroll physics for environments that prevent the scroll offset from reaching beyond the bounds of the content. 
[ClampingScrollSimulation](https://api.flutter.dev/flutter/widgets/ClampingScrollSimulation-class.html)
    An implementation of scroll physics that aligns with Android. 
[ClipboardStatusNotifier](https://api.flutter.dev/flutter/widgets/ClipboardStatusNotifier-class.html)
    A [ValueNotifier](https://api.flutter.dev/flutter/foundation/ValueNotifier-class.html) whose [value](https://api.flutter.dev/flutter/foundation/ValueNotifier/value.html) indicates whether the current contents of the clipboard can be pasted. 
[ClipContext](https://api.flutter.dev/flutter/painting/ClipContext-class.html)
    Clip utilities used by [PaintingContext](https://api.flutter.dev/flutter/rendering/PaintingContext-class.html). 
[ClipOval](https://api.flutter.dev/flutter/widgets/ClipOval-class.html)
    A widget that clips its child using an oval. 
[ClipPath](https://api.flutter.dev/flutter/widgets/ClipPath-class.html)
    A widget that clips its child using a path. 
[ClipRect](https://api.flutter.dev/flutter/widgets/ClipRect-class.html)
    A widget that clips its child using a rectangle. 
[ClipRRect](https://api.flutter.dev/flutter/widgets/ClipRRect-class.html)
    A widget that clips its child using a rounded rectangle. 
[Color](https://api.flutter.dev/flutter/dart-ui/Color-class.html)
    An immutable 32 bit color value in ARGB format. 
[ColoredBox](https://api.flutter.dev/flutter/widgets/ColoredBox-class.html)
    A widget that paints its area with a specified [Color](https://api.flutter.dev/flutter/dart-ui/Color-class.html) and then draws its child on top of that color. 
[ColorFilter](https://api.flutter.dev/flutter/dart-ui/ColorFilter-class.html)
    A description of a color filter to apply when drawing a shape or compositing a layer with a particular [Paint](https://api.flutter.dev/flutter/dart-ui/Paint-class.html). A color filter is a function that takes two colors, and outputs one color. When applied during compositing, it is independently applied to each pixel of the layer being drawn before the entire layer is merged with the destination. 
[ColorFiltered](https://api.flutter.dev/flutter/widgets/ColorFiltered-class.html)
    Applies a [ColorFilter](https://api.flutter.dev/flutter/dart-ui/ColorFilter-class.html) to its child. 
[ColorProperty](https://api.flutter.dev/flutter/painting/ColorProperty-class.html)
    [DiagnosticsProperty](https://api.flutter.dev/flutter/foundation/DiagnosticsProperty-class.html) that has an [Color](https://api.flutter.dev/flutter/dart-ui/Color-class.html) as value. 
[ColorSwatch](https://api.flutter.dev/flutter/painting/ColorSwatch-class.html)<T>
    A color that has a small table of related colors called a "swatch". 
[ColorTween](https://api.flutter.dev/flutter/animation/ColorTween-class.html)
    An interpolation between two colors. 
[Column](https://api.flutter.dev/flutter/widgets/Column-class.html)
    A widget that displays its children in a vertical array. 
[ComponentElement](https://api.flutter.dev/flutter/widgets/ComponentElement-class.html)
    An [Element](https://api.flutter.dev/flutter/widgets/Element-class.html) that composes other [Element](https://api.flutter.dev/flutter/widgets/Element-class.html)s. 
[CompositedTransformFollower](https://api.flutter.dev/flutter/widgets/CompositedTransformFollower-class.html)
    A widget that follows a [CompositedTransformTarget](https://api.flutter.dev/flutter/widgets/CompositedTransformTarget-class.html). 
[CompositedTransformTarget](https://api.flutter.dev/flutter/widgets/CompositedTransformTarget-class.html)
    A widget that can be targeted by a [CompositedTransformFollower](https://api.flutter.dev/flutter/widgets/CompositedTransformFollower-class.html). 
[CompoundAnimation](https://api.flutter.dev/flutter/animation/CompoundAnimation-class.html)<T>
    An interface for combining multiple Animations. Subclasses need only implement the value getter to control how the child animations are combined. Can be chained to combine more than 2 animations. 
[ConstantTween](https://api.flutter.dev/flutter/animation/ConstantTween-class.html)<T>
    A tween with a constant value. 
[ConstrainedBox](https://api.flutter.dev/flutter/widgets/ConstrainedBox-class.html)
    A widget that imposes additional constraints on its child. 
[ConstrainedLayoutBuilder](https://api.flutter.dev/flutter/widgets/ConstrainedLayoutBuilder-class.html)<ConstraintType extends [Constraints](https://api.flutter.dev/flutter/rendering/Constraints-class.html)>
    An abstract superclass for widgets that defer their building until layout. 
[ConstraintsTransformBox](https://api.flutter.dev/flutter/widgets/ConstraintsTransformBox-class.html)
    A container widget that applies an arbitrary transform to its constraints, and sizes its child using the resulting [BoxConstraints](https://api.flutter.dev/flutter/rendering/BoxConstraints-class.html), optionally clipping, or treating the overflow as an error. 
[Container](https://api.flutter.dev/flutter/widgets/Container-class.html)
    A convenience widget that combines common painting, positioning, and sizing widgets. 
[ContentInsertionConfiguration](https://api.flutter.dev/flutter/widgets/ContentInsertionConfiguration-class.html)
    Configures the ability to insert media content through the soft keyboard. 
[ContextAction](https://api.flutter.dev/flutter/widgets/ContextAction-class.html)<T extends [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html)>
    An abstract [Action](https://api.flutter.dev/flutter/widgets/Action-class.html) subclass that adds an optional [BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) to the [invoke](https://api.flutter.dev/flutter/widgets/ContextAction/invoke.html) method to be able to provide context to actions. 
[ContextMenuButtonItem](https://api.flutter.dev/flutter/widgets/ContextMenuButtonItem-class.html)
    The type and callback for a context menu button. 
[ContextMenuController](https://api.flutter.dev/flutter/widgets/ContextMenuController-class.html)
    Builds and manages a context menu at a given location. 
[ContinuousRectangleBorder](https://api.flutter.dev/flutter/painting/ContinuousRectangleBorder-class.html)
    A rectangular border with smooth continuous transitions between the straight sides and the rounded corners. 
[CopySelectionTextIntent](https://api.flutter.dev/flutter/widgets/CopySelectionTextIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) that represents a user interaction that attempts to copy or cut the current selection in the field. 
[Cubic](https://api.flutter.dev/flutter/animation/Cubic-class.html)
    A cubic polynomial mapping of the unit interval. 
[Curve](https://api.flutter.dev/flutter/animation/Curve-class.html)
    An parametric animation easing curve, i.e. a mapping of the unit interval to the unit interval. 
[Curve2D](https://api.flutter.dev/flutter/animation/Curve2D-class.html)
    Abstract class that defines an API for evaluating 2D parametric curves. 
[Curve2DSample](https://api.flutter.dev/flutter/animation/Curve2DSample-class.html)
    A class that holds a sample of a 2D parametric curve, containing the [value](https://api.flutter.dev/flutter/animation/Curve2DSample/value.html) ([t](https://api.flutter.dev/flutter/animation/Curve2DSample/t.html)he X, Y coordinates) of the curve at the parametric value t. 
[CurvedAnimation](https://api.flutter.dev/flutter/animation/CurvedAnimation-class.html)
    An animation that applies a curve to another animation. 
[Curves](https://api.flutter.dev/flutter/animation/Curves-class.html)
    A collection of common animation curves. 
[CurveTween](https://api.flutter.dev/flutter/animation/CurveTween-class.html)
    Transforms the value of the given animation by the given curve. 
[CustomClipper](https://api.flutter.dev/flutter/rendering/CustomClipper-class.html)<T>
    An interface for providing custom clips. 
[CustomMultiChildLayout](https://api.flutter.dev/flutter/widgets/CustomMultiChildLayout-class.html)
    A widget that uses a delegate to size and position multiple children. 
[CustomPaint](https://api.flutter.dev/flutter/widgets/CustomPaint-class.html)
    A widget that provides a canvas on which to draw during the paint phase. 
[CustomPainter](https://api.flutter.dev/flutter/rendering/CustomPainter-class.html)
    The interface used by [CustomPaint](https://api.flutter.dev/flutter/widgets/CustomPaint-class.html) (in the widgets library) and [RenderCustomPaint](https://api.flutter.dev/flutter/rendering/RenderCustomPaint-class.html) (in the rendering library). 
[CustomPainterSemantics](https://api.flutter.dev/flutter/rendering/CustomPainterSemantics-class.html)
    Contains properties describing information drawn in a rectangle contained by the [Canvas](https://api.flutter.dev/flutter/dart-ui/Canvas-class.html) used by a [CustomPaint](https://api.flutter.dev/flutter/widgets/CustomPaint-class.html). 
[CustomScrollView](https://api.flutter.dev/flutter/widgets/CustomScrollView-class.html)
    A [ScrollView](https://api.flutter.dev/flutter/widgets/ScrollView-class.html) that creates custom scroll effects using [slivers](https://api.flutter.dev/flutter/widgets/CustomScrollView/slivers.html). 
[CustomSingleChildLayout](https://api.flutter.dev/flutter/widgets/CustomSingleChildLayout-class.html)
    A widget that defers the layout of its single child to a delegate. 
[DebugCreator](https://api.flutter.dev/flutter/widgets/DebugCreator-class.html)
    A wrapper class for the [Element](https://api.flutter.dev/flutter/widgets/Element-class.html) that is the creator of a [RenderObject](https://api.flutter.dev/flutter/rendering/RenderObject-class.html). 
[DecoratedBox](https://api.flutter.dev/flutter/widgets/DecoratedBox-class.html)
    A widget that paints a [Decoration](https://api.flutter.dev/flutter/painting/Decoration-class.html) either before or after its child paints. 
[DecoratedBoxTransition](https://api.flutter.dev/flutter/widgets/DecoratedBoxTransition-class.html)
    Animated version of a [DecoratedBox](https://api.flutter.dev/flutter/widgets/DecoratedBox-class.html) that animates the different properties of its [Decoration](https://api.flutter.dev/flutter/painting/Decoration-class.html). 
[Decoration](https://api.flutter.dev/flutter/painting/Decoration-class.html)
    A description of a box decoration (a decoration applied to a [Rect](https://api.flutter.dev/flutter/dart-ui/Rect-class.html)). 
[DecorationImage](https://api.flutter.dev/flutter/painting/DecorationImage-class.html)
    An image for a box decoration. 
[DecorationImagePainter](https://api.flutter.dev/flutter/painting/DecorationImagePainter-class.html)
    The painter for a [DecorationImage](https://api.flutter.dev/flutter/painting/DecorationImage-class.html). 
[DecorationTween](https://api.flutter.dev/flutter/widgets/DecorationTween-class.html)
    An interpolation between two [Decoration](https://api.flutter.dev/flutter/painting/Decoration-class.html)s. 
[DefaultAssetBundle](https://api.flutter.dev/flutter/widgets/DefaultAssetBundle-class.html)
    A widget that determines the default asset bundle for its descendants. 
[DefaultPlatformMenuDelegate](https://api.flutter.dev/flutter/widgets/DefaultPlatformMenuDelegate-class.html)
    The platform menu delegate that handles the built-in macOS platform menu generation using the 'flutter/menu' channel. 
[DefaultSelectionStyle](https://api.flutter.dev/flutter/widgets/DefaultSelectionStyle-class.html)
    The selection style to apply to descendant [EditableText](https://api.flutter.dev/flutter/widgets/EditableText-class.html) widgets which don't have an explicit style. 
[DefaultTextEditingShortcuts](https://api.flutter.dev/flutter/widgets/DefaultTextEditingShortcuts-class.html)
    A widget with the shortcuts used for the default text editing behavior. 
[DefaultTextHeightBehavior](https://api.flutter.dev/flutter/widgets/DefaultTextHeightBehavior-class.html)
    The [TextHeightBehavior](https://api.flutter.dev/flutter/dart-ui/TextHeightBehavior-class.html) that will apply to descendant [Text](https://api.flutter.dev/flutter/widgets/Text-class.html) and [EditableText](https://api.flutter.dev/flutter/widgets/EditableText-class.html) widgets which have not explicitly set [Text.textHeightBehavior](https://api.flutter.dev/flutter/widgets/Text/textHeightBehavior.html). 
[DefaultTextStyle](https://api.flutter.dev/flutter/widgets/DefaultTextStyle-class.html)
    The text style to apply to descendant [Text](https://api.flutter.dev/flutter/widgets/Text-class.html) widgets which don't have an explicit style. 
[DefaultTextStyleTransition](https://api.flutter.dev/flutter/widgets/DefaultTextStyleTransition-class.html)
    Animated version of a [DefaultTextStyle](https://api.flutter.dev/flutter/widgets/DefaultTextStyle-class.html) that animates the different properties of its [TextStyle](https://api.flutter.dev/flutter/painting/TextStyle-class.html). 
[DefaultTransitionDelegate](https://api.flutter.dev/flutter/widgets/DefaultTransitionDelegate-class.html)<T>
    The default implementation of [TransitionDelegate](https://api.flutter.dev/flutter/widgets/TransitionDelegate-class.html) that the [Navigator](https://api.flutter.dev/flutter/widgets/Navigator-class.html) will use if its [Navigator.transitionDelegate](https://api.flutter.dev/flutter/widgets/Navigator/transitionDelegate.html) is not specified. 
[DefaultWidgetsLocalizations](https://api.flutter.dev/flutter/widgets/DefaultWidgetsLocalizations-class.html)
    US English localizations for the widgets library. 
[DeleteCharacterIntent](https://api.flutter.dev/flutter/widgets/DeleteCharacterIntent-class.html)
    Deletes the character before or after the caret location, based on whether forward is true. 
[DeleteToLineBreakIntent](https://api.flutter.dev/flutter/widgets/DeleteToLineBreakIntent-class.html)
    Deletes from the current caret location to the previous or next soft or hard line break, based on whether forward is true. 
[DeleteToNextWordBoundaryIntent](https://api.flutter.dev/flutter/widgets/DeleteToNextWordBoundaryIntent-class.html)
    Deletes from the current caret location to the previous or next word boundary, based on whether forward is true. 
[DesktopTextSelectionToolbarLayoutDelegate](https://api.flutter.dev/flutter/widgets/DesktopTextSelectionToolbarLayoutDelegate-class.html)
    Positions the toolbar at [anchor](https://api.flutter.dev/flutter/widgets/DesktopTextSelectionToolbarLayoutDelegate/anchor.html) if it fits, otherwise moves it so that it just fits fully on-screen. 
[DevToolsDeepLinkProperty](https://api.flutter.dev/flutter/widgets/DevToolsDeepLinkProperty-class.html)
    Debugging message for DevTools deep links. 
[DiagnosticsNode](https://api.flutter.dev/flutter/foundation/DiagnosticsNode-class.html)
    Defines diagnostics data for a [value](https://api.flutter.dev/flutter/foundation/DiagnosticsNode/value.html). 
[DirectionalCaretMovementIntent](https://api.flutter.dev/flutter/widgets/DirectionalCaretMovementIntent-class.html)
    A [DirectionalTextEditingIntent](https://api.flutter.dev/flutter/widgets/DirectionalTextEditingIntent-class.html) that moves the caret or the selection to a new location. 
[DirectionalFocusAction](https://api.flutter.dev/flutter/widgets/DirectionalFocusAction-class.html)
    An [Action](https://api.flutter.dev/flutter/widgets/Action-class.html) that moves the focus to the focusable node in the direction configured by the associated [DirectionalFocusIntent.direction](https://api.flutter.dev/flutter/widgets/DirectionalFocusIntent/direction.html). 
[DirectionalFocusIntent](https://api.flutter.dev/flutter/widgets/DirectionalFocusIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) that represents moving to the next focusable node in the given [direction](https://api.flutter.dev/flutter/widgets/DirectionalFocusIntent/direction.html). 
[Directionality](https://api.flutter.dev/flutter/widgets/Directionality-class.html)
    A widget that determines the ambient directionality of text and text-direction-sensitive render objects. 
[DirectionalTextEditingIntent](https://api.flutter.dev/flutter/widgets/DirectionalTextEditingIntent-class.html)
    A text editing related [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) that performs an operation towards a given direction of the current caret location. 
[DismissAction](https://api.flutter.dev/flutter/widgets/DismissAction-class.html)
    An [Action](https://api.flutter.dev/flutter/widgets/Action-class.html) that dismisses the focused widget. 
[Dismissible](https://api.flutter.dev/flutter/widgets/Dismissible-class.html)
    A widget that can be dismissed by dragging in the indicated [direction](https://api.flutter.dev/flutter/widgets/Dismissible/direction.html). 
[DismissIntent](https://api.flutter.dev/flutter/widgets/DismissIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) that dismisses the currently focused widget. 
[DismissUpdateDetails](https://api.flutter.dev/flutter/widgets/DismissUpdateDetails-class.html)
    Details for [DismissUpdateCallback](https://api.flutter.dev/flutter/widgets/DismissUpdateCallback.html). 
[DisplayFeatureSubScreen](https://api.flutter.dev/flutter/widgets/DisplayFeatureSubScreen-class.html)
    Positions [child](https://api.flutter.dev/flutter/widgets/DisplayFeatureSubScreen/child.html) such that it avoids overlapping any [DisplayFeature](https://api.flutter.dev/flutter/dart-ui/DisplayFeature-class.html) that splits the screen into sub-screens. 
[DisposableBuildContext](https://api.flutter.dev/flutter/widgets/DisposableBuildContext-class.html)<T extends [State](https://api.flutter.dev/flutter/widgets/State-class.html)<[StatefulWidget](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html)>>
    Provides non-leaking access to a [BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html). 
[DoNothingAction](https://api.flutter.dev/flutter/widgets/DoNothingAction-class.html)
    An [Action](https://api.flutter.dev/flutter/widgets/Action-class.html) that doesn't perform any action when invoked. 
[DoNothingAndStopPropagationIntent](https://api.flutter.dev/flutter/widgets/DoNothingAndStopPropagationIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) that is bound to a [DoNothingAction](https://api.flutter.dev/flutter/widgets/DoNothingAction-class.html), but, in addition to not performing an action, also stops the propagation of the key event bound to this intent to other key event handlers in the focus chain. 
[DoNothingAndStopPropagationTextIntent](https://api.flutter.dev/flutter/widgets/DoNothingAndStopPropagationTextIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) to send the event straight to the engine. 
[DoNothingIntent](https://api.flutter.dev/flutter/widgets/DoNothingIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) that is bound to a [DoNothingAction](https://api.flutter.dev/flutter/widgets/DoNothingAction-class.html). 
[DragDownDetails](https://api.flutter.dev/flutter/gestures/DragDownDetails-class.html)
    Details object for callbacks that use [GestureDragDownCallback](https://api.flutter.dev/flutter/gestures/GestureDragDownCallback.html). 
[DragEndDetails](https://api.flutter.dev/flutter/gestures/DragEndDetails-class.html)
    Details object for callbacks that use [GestureDragEndCallback](https://api.flutter.dev/flutter/gestures/GestureDragEndCallback.html). 
[Draggable](https://api.flutter.dev/flutter/widgets/Draggable-class.html)<T extends [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)>
    A widget that can be dragged from to a [DragTarget](https://api.flutter.dev/flutter/widgets/DragTarget-class.html). 
[DraggableDetails](https://api.flutter.dev/flutter/widgets/DraggableDetails-class.html)
    Represents the details when a specific pointer event occurred on the [Draggable](https://api.flutter.dev/flutter/widgets/Draggable-class.html). 
[DraggableScrollableActuator](https://api.flutter.dev/flutter/widgets/DraggableScrollableActuator-class.html)
    A widget that can notify a descendent [DraggableScrollableSheet](https://api.flutter.dev/flutter/widgets/DraggableScrollableSheet-class.html) that it should reset its position to the initial state. 
[DraggableScrollableController](https://api.flutter.dev/flutter/widgets/DraggableScrollableController-class.html)
    Controls a [DraggableScrollableSheet](https://api.flutter.dev/flutter/widgets/DraggableScrollableSheet-class.html). 
[DraggableScrollableNotification](https://api.flutter.dev/flutter/widgets/DraggableScrollableNotification-class.html)
    A [Notification](https://api.flutter.dev/flutter/widgets/Notification-class.html) related to the extent, which is the size, and scroll offset, which is the position of the child list, of the [DraggableScrollableSheet](https://api.flutter.dev/flutter/widgets/DraggableScrollableSheet-class.html). 
[DraggableScrollableSheet](https://api.flutter.dev/flutter/widgets/DraggableScrollableSheet-class.html)
    A container for a [Scrollable](https://api.flutter.dev/flutter/widgets/Scrollable-class.html) that responds to drag gestures by resizing the scrollable until a limit is reached, and then scrolling. 
[DragScrollActivity](https://api.flutter.dev/flutter/widgets/DragScrollActivity-class.html)
    The activity a scroll view performs when the user drags their finger across the screen. 
[DragStartDetails](https://api.flutter.dev/flutter/gestures/DragStartDetails-class.html)
    Details object for callbacks that use [GestureDragStartCallback](https://api.flutter.dev/flutter/gestures/GestureDragStartCallback.html). 
[DragTarget](https://api.flutter.dev/flutter/widgets/DragTarget-class.html)<T extends [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)>
    A widget that receives data when a [Draggable](https://api.flutter.dev/flutter/widgets/Draggable-class.html) widget is dropped. 
[DragTargetDetails](https://api.flutter.dev/flutter/widgets/DragTargetDetails-class.html)<T>
    Represents the details when a pointer event occurred on the [DragTarget](https://api.flutter.dev/flutter/widgets/DragTarget-class.html). 
[DragUpdateDetails](https://api.flutter.dev/flutter/gestures/DragUpdateDetails-class.html)
    Details object for callbacks that use [GestureDragUpdateCallback](https://api.flutter.dev/flutter/gestures/GestureDragUpdateCallback.html). 
[DrivenScrollActivity](https://api.flutter.dev/flutter/widgets/DrivenScrollActivity-class.html)
    An activity that animates a scroll view based on animation parameters. 
[DualTransitionBuilder](https://api.flutter.dev/flutter/widgets/DualTransitionBuilder-class.html)
    A transition builder that animates its [child](https://api.flutter.dev/flutter/widgets/DualTransitionBuilder/child.html) based on the [AnimationStatus](https://api.flutter.dev/flutter/animation/AnimationStatus.html) of the provided [animation](https://api.flutter.dev/flutter/widgets/DualTransitionBuilder/animation.html). 
[EdgeDraggingAutoScroller](https://api.flutter.dev/flutter/widgets/EdgeDraggingAutoScroller-class.html)
    An auto scroller that scrolls the [scrollable](https://api.flutter.dev/flutter/widgets/EdgeDraggingAutoScroller/scrollable.html) if a drag gesture drags close to its edge. 
[EdgeInsets](https://api.flutter.dev/flutter/painting/EdgeInsets-class.html)
    An immutable set of offsets in each of the four cardinal directions. 
[EdgeInsetsDirectional](https://api.flutter.dev/flutter/painting/EdgeInsetsDirectional-class.html)
    An immutable set of offsets in each of the four cardinal directions, but whose horizontal components are dependent on the writing direction. 
[EdgeInsetsGeometry](https://api.flutter.dev/flutter/painting/EdgeInsetsGeometry-class.html)
    Base class for [EdgeInsets](https://api.flutter.dev/flutter/painting/EdgeInsets-class.html) that allows for text-direction aware resolution. 
[EdgeInsetsGeometryTween](https://api.flutter.dev/flutter/widgets/EdgeInsetsGeometryTween-class.html)
    An interpolation between two [EdgeInsetsGeometry](https://api.flutter.dev/flutter/painting/EdgeInsetsGeometry-class.html)s. 
[EdgeInsetsTween](https://api.flutter.dev/flutter/widgets/EdgeInsetsTween-class.html)
    An interpolation between two [EdgeInsets](https://api.flutter.dev/flutter/painting/EdgeInsets-class.html)s. 
[EditableText](https://api.flutter.dev/flutter/widgets/EditableText-class.html)
    A basic text input field. 
[EditableTextState](https://api.flutter.dev/flutter/widgets/EditableTextState-class.html)
    State for a [EditableText](https://api.flutter.dev/flutter/widgets/EditableText-class.html). 
[ElasticInCurve](https://api.flutter.dev/flutter/animation/ElasticInCurve-class.html)
    An oscillating curve that grows in magnitude while overshooting its bounds. 
[ElasticInOutCurve](https://api.flutter.dev/flutter/animation/ElasticInOutCurve-class.html)
    An oscillating curve that grows and then shrinks in magnitude while overshooting its bounds. 
[ElasticOutCurve](https://api.flutter.dev/flutter/animation/ElasticOutCurve-class.html)
    An oscillating curve that shrinks in magnitude while overshooting its bounds. 
[Element](https://api.flutter.dev/flutter/widgets/Element-class.html)
    An instantiation of a [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) at a particular location in the tree. 
[EmptyTextSelectionControls](https://api.flutter.dev/flutter/widgets/EmptyTextSelectionControls-class.html)
    Text selection controls that do not show any toolbars or handles. 
[ErrorDescription](https://api.flutter.dev/flutter/foundation/ErrorDescription-class.html)
    An explanation of the problem and its cause, any information that may help track down the problem, background information, etc. 
[ErrorHint](https://api.flutter.dev/flutter/foundation/ErrorHint-class.html)
    An [ErrorHint](https://api.flutter.dev/flutter/foundation/ErrorHint-class.html) provides specific, non-obvious advice that may be applicable. 
[ErrorSummary](https://api.flutter.dev/flutter/foundation/ErrorSummary-class.html)
    A short (one line) description of the problem that was detected. 
[ErrorWidget](https://api.flutter.dev/flutter/widgets/ErrorWidget-class.html)
    A widget that renders an exception's message. 
[ExactAssetImage](https://api.flutter.dev/flutter/painting/ExactAssetImage-class.html)
    Fetches an image from an [AssetBundle](https://api.flutter.dev/flutter/services/AssetBundle-class.html), associating it with the given scale. 
[ExcludeFocus](https://api.flutter.dev/flutter/widgets/ExcludeFocus-class.html)
    A widget that controls whether or not the descendants of this widget are focusable. 
[ExcludeFocusTraversal](https://api.flutter.dev/flutter/widgets/ExcludeFocusTraversal-class.html)
    A widget that controls whether or not the descendants of this widget are traversable. 
[ExcludeSemantics](https://api.flutter.dev/flutter/widgets/ExcludeSemantics-class.html)
    A widget that drops all the semantics of its descendants. 
[Expanded](https://api.flutter.dev/flutter/widgets/Expanded-class.html)
    A widget that expands a child of a [Row](https://api.flutter.dev/flutter/widgets/Row-class.html), [Column](https://api.flutter.dev/flutter/widgets/Column-class.html), or [Flex](https://api.flutter.dev/flutter/widgets/Flex-class.html) so that the child fills the available space. 
[ExpandSelectionToDocumentBoundaryIntent](https://api.flutter.dev/flutter/widgets/ExpandSelectionToDocumentBoundaryIntent-class.html)
    Expands the current selection to the document boundary in the direction given by [forward](https://api.flutter.dev/flutter/widgets/DirectionalTextEditingIntent/forward.html). 
[ExpandSelectionToLineBreakIntent](https://api.flutter.dev/flutter/widgets/ExpandSelectionToLineBreakIntent-class.html)
    Expands the current selection to the closest line break in the direction given by [forward](https://api.flutter.dev/flutter/widgets/DirectionalTextEditingIntent/forward.html). 
[ExtendSelectionByCharacterIntent](https://api.flutter.dev/flutter/widgets/ExtendSelectionByCharacterIntent-class.html)
    Extends, or moves the current selection from the current [TextSelection.extent](https://api.flutter.dev/flutter/services/TextSelection/extent.html) position to the previous or the next character boundary. 
[ExtendSelectionByPageIntent](https://api.flutter.dev/flutter/widgets/ExtendSelectionByPageIntent-class.html)
    Scrolls up or down by page depending on the [forward](https://api.flutter.dev/flutter/widgets/DirectionalTextEditingIntent/forward.html) parameter. Extends the selection up or down by page based on the [forward](https://api.flutter.dev/flutter/widgets/DirectionalTextEditingIntent/forward.html) parameter. 
[ExtendSelectionToDocumentBoundaryIntent](https://api.flutter.dev/flutter/widgets/ExtendSelectionToDocumentBoundaryIntent-class.html)
    Extends, or moves the current selection from the current [TextSelection.extent](https://api.flutter.dev/flutter/services/TextSelection/extent.html) position to the start or the end of the document. 
[ExtendSelectionToLineBreakIntent](https://api.flutter.dev/flutter/widgets/ExtendSelectionToLineBreakIntent-class.html)
    Extends, or moves the current selection from the current [TextSelection.extent](https://api.flutter.dev/flutter/services/TextSelection/extent.html) position to the closest line break in the direction given by [forward](https://api.flutter.dev/flutter/widgets/DirectionalTextEditingIntent/forward.html). 
[ExtendSelectionToNextParagraphBoundaryIntent](https://api.flutter.dev/flutter/widgets/ExtendSelectionToNextParagraphBoundaryIntent-class.html)
    Extends, or moves the current selection from the current [TextSelection.extent](https://api.flutter.dev/flutter/services/TextSelection/extent.html) position to the previous or the next paragraph boundary. 
[ExtendSelectionToNextParagraphBoundaryOrCaretLocationIntent](https://api.flutter.dev/flutter/widgets/ExtendSelectionToNextParagraphBoundaryOrCaretLocationIntent-class.html)
    Extends, or moves the current selection from the current [TextSelection.extent](https://api.flutter.dev/flutter/services/TextSelection/extent.html) position to the previous or the next paragraph boundary depending on the [forward](https://api.flutter.dev/flutter/widgets/DirectionalTextEditingIntent/forward.html) parameter. 
[ExtendSelectionToNextWordBoundaryIntent](https://api.flutter.dev/flutter/widgets/ExtendSelectionToNextWordBoundaryIntent-class.html)
    Extends, or moves the current selection from the current [TextSelection.extent](https://api.flutter.dev/flutter/services/TextSelection/extent.html) position to the previous or the next word boundary. 
[ExtendSelectionToNextWordBoundaryOrCaretLocationIntent](https://api.flutter.dev/flutter/widgets/ExtendSelectionToNextWordBoundaryOrCaretLocationIntent-class.html)
    Extends, or moves the current selection from the current [TextSelection.extent](https://api.flutter.dev/flutter/services/TextSelection/extent.html) position to the previous or the next word boundary, or the [TextSelection.base](https://api.flutter.dev/flutter/services/TextSelection/base.html) position if it's closer in the move direction. 
[ExtendSelectionVerticallyToAdjacentLineIntent](https://api.flutter.dev/flutter/widgets/ExtendSelectionVerticallyToAdjacentLineIntent-class.html)
    Extends, or moves the current selection from the current [TextSelection.extent](https://api.flutter.dev/flutter/services/TextSelection/extent.html) position to the closest position on the adjacent line. 
[ExtendSelectionVerticallyToAdjacentPageIntent](https://api.flutter.dev/flutter/widgets/ExtendSelectionVerticallyToAdjacentPageIntent-class.html)
    Expands, or moves the current selection from the current [TextSelection.extent](https://api.flutter.dev/flutter/services/TextSelection/extent.html) position to the closest position on the adjacent page. 
[FadeInImage](https://api.flutter.dev/flutter/widgets/FadeInImage-class.html)
    An image that shows a [placeholder](https://api.flutter.dev/flutter/widgets/FadeInImage/placeholder.html) [image](https://api.flutter.dev/flutter/widgets/FadeInImage/image.html) while the target image is loading, then fades in the new image when it loads. 
[FadeTransition](https://api.flutter.dev/flutter/widgets/FadeTransition-class.html)
    Animates the opacity of a widget. 
[FileImage](https://api.flutter.dev/flutter/painting/FileImage-class.html)
    Decodes the given [File](https://api.flutter.dev/flutter/dart-io/File-class.html) object as an image, associating it with the given scale. 
[FittedBox](https://api.flutter.dev/flutter/widgets/FittedBox-class.html)
    Scales and positions its child within itself according to [fit](https://api.flutter.dev/flutter/widgets/FittedBox/fit.html). 
[FittedSizes](https://api.flutter.dev/flutter/painting/FittedSizes-class.html)
    The pair of sizes returned by [applyBoxFit](https://api.flutter.dev/flutter/painting/applyBoxFit.html). 
[FixedColumnWidth](https://api.flutter.dev/flutter/rendering/FixedColumnWidth-class.html)
    Sizes the column to a specific number of pixels. 
[FixedExtentMetrics](https://api.flutter.dev/flutter/widgets/FixedExtentMetrics-class.html)
    Metrics for a [ScrollPosition](https://api.flutter.dev/flutter/widgets/ScrollPosition-class.html) to a scroll view with fixed item sizes. 
[FixedExtentScrollController](https://api.flutter.dev/flutter/widgets/FixedExtentScrollController-class.html)
    A controller for scroll views whose items have the same size. 
[FixedExtentScrollPhysics](https://api.flutter.dev/flutter/widgets/FixedExtentScrollPhysics-class.html)
    A snapping physics that always lands directly on items instead of anywhere within the scroll extent. 
[FixedScrollMetrics](https://api.flutter.dev/flutter/widgets/FixedScrollMetrics-class.html)
    An immutable snapshot of values associated with a [Scrollable](https://api.flutter.dev/flutter/widgets/Scrollable-class.html) viewport. 
[Flex](https://api.flutter.dev/flutter/widgets/Flex-class.html)
    A widget that displays its children in a one-dimensional array. 
[FlexColumnWidth](https://api.flutter.dev/flutter/rendering/FlexColumnWidth-class.html)
    Sizes the column by taking a part of the remaining space once all the other columns have been laid out. 
[Flexible](https://api.flutter.dev/flutter/widgets/Flexible-class.html)
    A widget that controls how a child of a [Row](https://api.flutter.dev/flutter/widgets/Row-class.html), [Column](https://api.flutter.dev/flutter/widgets/Column-class.html), or [Flex](https://api.flutter.dev/flutter/widgets/Flex-class.html) flexes. 
[FlippedCurve](https://api.flutter.dev/flutter/animation/FlippedCurve-class.html)
    A curve that is the reversed inversion of its given curve. 
[FlippedTweenSequence](https://api.flutter.dev/flutter/animation/FlippedTweenSequence-class.html)
    Enables creating a flipped [Animation](https://api.flutter.dev/flutter/animation/Animation-class.html) whose value is defined by a sequence of [Tween](https://api.flutter.dev/flutter/animation/Tween-class.html)s. 
[Flow](https://api.flutter.dev/flutter/widgets/Flow-class.html)
    A widget that sizes and positions children efficiently, according to the logic in a [FlowDelegate](https://api.flutter.dev/flutter/rendering/FlowDelegate-class.html). 
[FlowDelegate](https://api.flutter.dev/flutter/rendering/FlowDelegate-class.html)
    A delegate that controls the appearance of a flow layout. 
[FlowPaintingContext](https://api.flutter.dev/flutter/rendering/FlowPaintingContext-class.html)
    A context in which a [FlowDelegate](https://api.flutter.dev/flutter/rendering/FlowDelegate-class.html) paints. 
[FlutterErrorDetails](https://api.flutter.dev/flutter/foundation/FlutterErrorDetails-class.html)
    Class for information provided to [FlutterExceptionHandler](https://api.flutter.dev/flutter/foundation/FlutterExceptionHandler.html) callbacks. 
[FlutterLogoDecoration](https://api.flutter.dev/flutter/painting/FlutterLogoDecoration-class.html)
    An immutable description of how to paint Flutter's logo. 
[Focus](https://api.flutter.dev/flutter/widgets/Focus-class.html)
    A widget that manages a [FocusNode](https://api.flutter.dev/flutter/widgets/FocusNode-class.html) to allow keyboard focus to be given to this widget and its descendants. 
[FocusableActionDetector](https://api.flutter.dev/flutter/widgets/FocusableActionDetector-class.html)
    A widget that combines the functionality of [Actions](https://api.flutter.dev/flutter/widgets/Actions-class.html), [Shortcuts](https://api.flutter.dev/flutter/widgets/Shortcuts-class.html), [MouseRegion](https://api.flutter.dev/flutter/widgets/MouseRegion-class.html) and a [Focus](https://api.flutter.dev/flutter/widgets/Focus-class.html) widget to create a detector that defines actions and key bindings, and provides callbacks for handling focus and hover highlights. 
[FocusAttachment](https://api.flutter.dev/flutter/widgets/FocusAttachment-class.html)
    An attachment point for a [FocusNode](https://api.flutter.dev/flutter/widgets/FocusNode-class.html). 
[FocusManager](https://api.flutter.dev/flutter/widgets/FocusManager-class.html)
    Manages the focus tree. 
[FocusNode](https://api.flutter.dev/flutter/widgets/FocusNode-class.html)
    An object that can be used by a stateful widget to obtain the keyboard focus and to handle keyboard events. 
[FocusOrder](https://api.flutter.dev/flutter/widgets/FocusOrder-class.html)
    Base class for all sort orders for [OrderedTraversalPolicy](https://api.flutter.dev/flutter/widgets/OrderedTraversalPolicy-class.html) traversal. 
[FocusScope](https://api.flutter.dev/flutter/widgets/FocusScope-class.html)
    A [FocusScope](https://api.flutter.dev/flutter/widgets/FocusScope-class.html) is similar to a [Focus](https://api.flutter.dev/flutter/widgets/Focus-class.html), but also serves as a scope for its descendants, restricting focus traversal to the scoped controls. 
[FocusScopeNode](https://api.flutter.dev/flutter/widgets/FocusScopeNode-class.html)
    A subclass of [FocusNode](https://api.flutter.dev/flutter/widgets/FocusNode-class.html) that acts as a scope for its descendants, maintaining information about which descendant is currently or was last focused. 
[FocusTraversalGroup](https://api.flutter.dev/flutter/widgets/FocusTraversalGroup-class.html)
    A widget that describes the inherited focus policy for focus traversal for its descendants, grouping them into a separate traversal group. 
[FocusTraversalOrder](https://api.flutter.dev/flutter/widgets/FocusTraversalOrder-class.html)
    An inherited widget that describes the order in which its child subtree should be traversed. 
[FocusTraversalPolicy](https://api.flutter.dev/flutter/widgets/FocusTraversalPolicy-class.html)
    Determines how focusable widgets are traversed within a [FocusTraversalGroup](https://api.flutter.dev/flutter/widgets/FocusTraversalGroup-class.html). 
[FontWeight](https://api.flutter.dev/flutter/dart-ui/FontWeight-class.html)
    The thickness of the glyphs used to draw the text 
[ForcePressDetails](https://api.flutter.dev/flutter/gestures/ForcePressDetails-class.html)
    Details object for callbacks that use [GestureForcePressStartCallback](https://api.flutter.dev/flutter/gestures/GestureForcePressStartCallback.html), [GestureForcePressPeakCallback](https://api.flutter.dev/flutter/gestures/GestureForcePressPeakCallback.html), [GestureForcePressEndCallback](https://api.flutter.dev/flutter/gestures/GestureForcePressEndCallback.html) or [GestureForcePressUpdateCallback](https://api.flutter.dev/flutter/gestures/GestureForcePressUpdateCallback.html). 
[Form](https://api.flutter.dev/flutter/widgets/Form-class.html)
    An optional container for grouping together multiple form field widgets (e.g. [TextField](https://api.flutter.dev/flutter/material/TextField-class.html) widgets). 
[FormField](https://api.flutter.dev/flutter/widgets/FormField-class.html)<T>
    A single form field. 
[FormFieldState](https://api.flutter.dev/flutter/widgets/FormFieldState-class.html)<T>
    The current state of a [FormField](https://api.flutter.dev/flutter/widgets/FormField-class.html). Passed to the [FormFieldBuilder](https://api.flutter.dev/flutter/widgets/FormFieldBuilder.html) method for use in constructing the form field's widget. 
[FormState](https://api.flutter.dev/flutter/widgets/FormState-class.html)
    State associated with a [Form](https://api.flutter.dev/flutter/widgets/Form-class.html) widget. 
[FractionallySizedBox](https://api.flutter.dev/flutter/widgets/FractionallySizedBox-class.html)
    A widget that sizes its child to a fraction of the total available space. For more details about the layout algorithm, see [RenderFractionallySizedOverflowBox](https://api.flutter.dev/flutter/rendering/RenderFractionallySizedOverflowBox-class.html). 
[FractionalOffset](https://api.flutter.dev/flutter/painting/FractionalOffset-class.html)
    An offset that's expressed as a fraction of a [Size](https://api.flutter.dev/flutter/dart-ui/Size-class.html). 
[FractionalOffsetTween](https://api.flutter.dev/flutter/rendering/FractionalOffsetTween-class.html)
    An interpolation between two fractional offsets. 
[FractionalTranslation](https://api.flutter.dev/flutter/widgets/FractionalTranslation-class.html)
    Applies a translation transformation before painting its child. 
[FractionColumnWidth](https://api.flutter.dev/flutter/rendering/FractionColumnWidth-class.html)
    Sizes the column to a fraction of the table's constraints' maxWidth. 
[FutureBuilder](https://api.flutter.dev/flutter/widgets/FutureBuilder-class.html)<T>
    A widget that builds itself based on the latest snapshot of interaction with a [Future](https://api.flutter.dev/flutter/dart-async/Future-class.html). 
[GestureDetector](https://api.flutter.dev/flutter/widgets/GestureDetector-class.html)
    A widget that detects gestures. 
[GestureRecognizerFactory](https://api.flutter.dev/flutter/widgets/GestureRecognizerFactory-class.html)<T extends [GestureRecognizer](https://api.flutter.dev/flutter/gestures/GestureRecognizer-class.html)>
    Factory for creating gesture recognizers. 
[GestureRecognizerFactoryWithHandlers](https://api.flutter.dev/flutter/widgets/GestureRecognizerFactoryWithHandlers-class.html)<T extends [GestureRecognizer](https://api.flutter.dev/flutter/gestures/GestureRecognizer-class.html)>
    Factory for creating gesture recognizers that delegates to callbacks. 
[GlobalKey](https://api.flutter.dev/flutter/widgets/GlobalKey-class.html)<T extends [State](https://api.flutter.dev/flutter/widgets/State-class.html)<[StatefulWidget](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html)>>
    A key that is unique across the entire app. 
[GlobalObjectKey](https://api.flutter.dev/flutter/widgets/GlobalObjectKey-class.html)<T extends [State](https://api.flutter.dev/flutter/widgets/State-class.html)<[StatefulWidget](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html)>>
    A global key that takes its identity from the object used as its value. 
[GlowingOverscrollIndicator](https://api.flutter.dev/flutter/widgets/GlowingOverscrollIndicator-class.html)
    A visual indication that a scroll view has overscrolled. 
[Gradient](https://api.flutter.dev/flutter/painting/Gradient-class.html)
    A 2D gradient. 
[GradientRotation](https://api.flutter.dev/flutter/painting/GradientRotation-class.html)
    A [GradientTransform](https://api.flutter.dev/flutter/painting/GradientTransform-class.html) that rotates the gradient around the center-point of its bounding box. 
[GradientTransform](https://api.flutter.dev/flutter/painting/GradientTransform-class.html)
    Base class for transforming gradient shaders without applying the same transform to the entire canvas. 
[GridPaper](https://api.flutter.dev/flutter/widgets/GridPaper-class.html)
    A widget that draws a rectilinear grid of lines one pixel wide. 
[GridView](https://api.flutter.dev/flutter/widgets/GridView-class.html)
    A scrollable, 2D array of widgets. 
[Hero](https://api.flutter.dev/flutter/widgets/Hero-class.html)
    A widget that marks its child as being a candidate for [hero animations](https://flutter.dev/docs/development/ui/animations/hero-animations). 
[HeroController](https://api.flutter.dev/flutter/widgets/HeroController-class.html)
    A [Navigator](https://api.flutter.dev/flutter/widgets/Navigator-class.html) observer that manages [Hero](https://api.flutter.dev/flutter/widgets/Hero-class.html) transitions. 
[HeroControllerScope](https://api.flutter.dev/flutter/widgets/HeroControllerScope-class.html)
    An inherited widget to host a hero controller. 
[HeroMode](https://api.flutter.dev/flutter/widgets/HeroMode-class.html)
    Enables or disables [Hero](https://api.flutter.dev/flutter/widgets/Hero-class.html)es in the widget subtree. 
[HoldScrollActivity](https://api.flutter.dev/flutter/widgets/HoldScrollActivity-class.html)
    A scroll activity that does nothing but can be released to resume normal idle behavior. 
[HSLColor](https://api.flutter.dev/flutter/painting/HSLColor-class.html)
    A color represented using [alpha](https://api.flutter.dev/flutter/painting/HSLColor/alpha.html), [hue](https://api.flutter.dev/flutter/painting/HSLColor/hue.html), [saturation](https://api.flutter.dev/flutter/painting/HSLColor/saturation.html), and [lightness](https://api.flutter.dev/flutter/painting/HSLColor/lightness.html). 
[HSVColor](https://api.flutter.dev/flutter/painting/HSVColor-class.html)
    A color represented using [alpha](https://api.flutter.dev/flutter/painting/HSVColor/alpha.html), [hue](https://api.flutter.dev/flutter/painting/HSVColor/hue.html), [saturation](https://api.flutter.dev/flutter/painting/HSVColor/saturation.html), and [value](https://api.flutter.dev/flutter/painting/HSVColor/value.html). 
[HtmlElementView](https://api.flutter.dev/flutter/widgets/HtmlElementView-class.html)
    Embeds an HTML element in the Widget hierarchy in Flutter Web. 
[Icon](https://api.flutter.dev/flutter/widgets/Icon-class.html)
    A graphical icon widget drawn with a glyph from a font described in an [IconData](https://api.flutter.dev/flutter/widgets/IconData-class.html) such as material's predefined [IconData](https://api.flutter.dev/flutter/widgets/IconData-class.html)s in [Icons](https://api.flutter.dev/flutter/material/Icons-class.html). 
[IconData](https://api.flutter.dev/flutter/widgets/IconData-class.html)
    A description of an icon fulfilled by a font glyph. 
[IconDataProperty](https://api.flutter.dev/flutter/widgets/IconDataProperty-class.html)
    [DiagnosticsProperty](https://api.flutter.dev/flutter/foundation/DiagnosticsProperty-class.html) that has an [IconData](https://api.flutter.dev/flutter/widgets/IconData-class.html) as value. 
[IconTheme](https://api.flutter.dev/flutter/widgets/IconTheme-class.html)
    Controls the default properties of icons in a widget subtree. 
[IconThemeData](https://api.flutter.dev/flutter/widgets/IconThemeData-class.html)
    Defines the size, font variations, color, opacity, and shadows of icons. 
[IdleScrollActivity](https://api.flutter.dev/flutter/widgets/IdleScrollActivity-class.html)
    A scroll activity that does nothing. 
[IgnorePointer](https://api.flutter.dev/flutter/widgets/IgnorePointer-class.html)
    A widget that is invisible during hit testing. 
[Image](https://api.flutter.dev/flutter/widgets/Image-class.html)
    A widget that displays an image. 
[ImageCache](https://api.flutter.dev/flutter/painting/ImageCache-class.html)
    Class for caching images. 
[ImageCacheStatus](https://api.flutter.dev/flutter/painting/ImageCacheStatus-class.html)
    Information about how the [ImageCache](https://api.flutter.dev/flutter/painting/ImageCache-class.html) is tracking an image. 
[ImageChunkEvent](https://api.flutter.dev/flutter/painting/ImageChunkEvent-class.html)
    An immutable notification of image bytes that have been incrementally loaded. 
[ImageConfiguration](https://api.flutter.dev/flutter/painting/ImageConfiguration-class.html)
    Configuration information passed to the [ImageProvider.resolve](https://api.flutter.dev/flutter/painting/ImageProvider/resolve.html) method to select a specific image. 
[ImageFiltered](https://api.flutter.dev/flutter/widgets/ImageFiltered-class.html)
    Applies an [ImageFilter](https://api.flutter.dev/flutter/dart-ui/ImageFilter-class.html) to its child. 
[ImageIcon](https://api.flutter.dev/flutter/widgets/ImageIcon-class.html)
    An icon that comes from an [ImageProvider](https://api.flutter.dev/flutter/painting/ImageProvider-class.html), e.g. an [AssetImage](https://api.flutter.dev/flutter/painting/AssetImage-class.html). 
[ImageInfo](https://api.flutter.dev/flutter/painting/ImageInfo-class.html)
    A [dart:ui.Image](https://api.flutter.dev/flutter/dart-ui/Image-class.html) object with its corresponding scale. 
[ImageProvider](https://api.flutter.dev/flutter/painting/ImageProvider-class.html)<T extends [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)>
    Identifies an image without committing to the precise final asset. This allows a set of images to be identified and for the precise image to later be resolved based on the environment, e.g. the device pixel ratio. 
[ImageShader](https://api.flutter.dev/flutter/dart-ui/ImageShader-class.html)
    A shader (as used by [Paint.shader](https://api.flutter.dev/flutter/dart-ui/Paint/shader.html)) that tiles an image. 
[ImageSizeInfo](https://api.flutter.dev/flutter/painting/ImageSizeInfo-class.html)
    Tracks the bytes used by a [dart:ui.Image](https://api.flutter.dev/flutter/dart-ui/Image-class.html) compared to the bytes needed to paint that image without scaling it. 
[ImageStream](https://api.flutter.dev/flutter/painting/ImageStream-class.html)
    A handle to an image resource. 
[ImageStreamCompleter](https://api.flutter.dev/flutter/painting/ImageStreamCompleter-class.html)
    Base class for those that manage the loading of [dart:ui.Image](https://api.flutter.dev/flutter/dart-ui/Image-class.html) objects for [ImageStream](https://api.flutter.dev/flutter/painting/ImageStream-class.html)s. 
[ImageStreamCompleterHandle](https://api.flutter.dev/flutter/painting/ImageStreamCompleterHandle-class.html)
    An opaque handle that keeps an [ImageStreamCompleter](https://api.flutter.dev/flutter/painting/ImageStreamCompleter-class.html) alive even if it has lost its last listener. 
[ImageStreamListener](https://api.flutter.dev/flutter/painting/ImageStreamListener-class.html)
    Interface for receiving notifications about the loading of an image. 
[ImageTilingInfo](https://api.flutter.dev/flutter/painting/ImageTilingInfo-class.html)
    Information that describes how to tile an image for a given [ImageRepeat](https://api.flutter.dev/flutter/painting/ImageRepeat.html) enum. 
[ImplicitlyAnimatedWidget](https://api.flutter.dev/flutter/widgets/ImplicitlyAnimatedWidget-class.html)
    An abstract class for building widgets that animate changes to their properties. 
[ImplicitlyAnimatedWidgetState](https://api.flutter.dev/flutter/widgets/ImplicitlyAnimatedWidgetState-class.html)<T extends [ImplicitlyAnimatedWidget](https://api.flutter.dev/flutter/widgets/ImplicitlyAnimatedWidget-class.html)>
    A base class for the State of widgets with implicit animations. 
[IndexedSemantics](https://api.flutter.dev/flutter/widgets/IndexedSemantics-class.html)
    A widget that annotates the child semantics with an index. 
[IndexedSlot](https://api.flutter.dev/flutter/widgets/IndexedSlot-class.html)<T extends [Element](https://api.flutter.dev/flutter/widgets/Element-class.html)?>
    A value for [Element.slot](https://api.flutter.dev/flutter/widgets/Element/slot.html) used for children of [MultiChildRenderObjectElement](https://api.flutter.dev/flutter/widgets/MultiChildRenderObjectElement-class.html)s. 
[IndexedStack](https://api.flutter.dev/flutter/widgets/IndexedStack-class.html)
    A [Stack](https://api.flutter.dev/flutter/widgets/Stack-class.html) that shows a single child from a list of children. 
[InheritedElement](https://api.flutter.dev/flutter/widgets/InheritedElement-class.html)
    An [Element](https://api.flutter.dev/flutter/widgets/Element-class.html) that uses an [InheritedWidget](https://api.flutter.dev/flutter/widgets/InheritedWidget-class.html) as its configuration. 
[InheritedModel](https://api.flutter.dev/flutter/widgets/InheritedModel-class.html)<T>
    An [InheritedWidget](https://api.flutter.dev/flutter/widgets/InheritedWidget-class.html) that's intended to be used as the base class for models whose dependents may only depend on one part or "aspect" of the overall model. 
[InheritedModelElement](https://api.flutter.dev/flutter/widgets/InheritedModelElement-class.html)<T>
    An [Element](https://api.flutter.dev/flutter/widgets/Element-class.html) that uses a [InheritedModel](https://api.flutter.dev/flutter/widgets/InheritedModel-class.html) as its configuration. 
[InheritedNotifier](https://api.flutter.dev/flutter/widgets/InheritedNotifier-class.html)<T extends [Listenable](https://api.flutter.dev/flutter/foundation/Listenable-class.html)>
    An inherited widget for a [Listenable](https://api.flutter.dev/flutter/foundation/Listenable-class.html) [notifier](https://api.flutter.dev/flutter/widgets/InheritedNotifier/notifier.html), which updates its dependencies when the [notifier](https://api.flutter.dev/flutter/widgets/InheritedNotifier/notifier.html) is triggered. 
[InheritedTheme](https://api.flutter.dev/flutter/widgets/InheritedTheme-class.html)
    An [InheritedWidget](https://api.flutter.dev/flutter/widgets/InheritedWidget-class.html) that defines visual properties like colors and text styles, which the [child](https://api.flutter.dev/flutter/widgets/ProxyWidget/child.html)'s subtree depends on. 
[InheritedWidget](https://api.flutter.dev/flutter/widgets/InheritedWidget-class.html)
    Base class for widgets that efficiently propagate information down the tree. 
[InlineSpan](https://api.flutter.dev/flutter/painting/InlineSpan-class.html)
    An immutable span of inline content which forms part of a paragraph. 
[InlineSpanSemanticsInformation](https://api.flutter.dev/flutter/painting/InlineSpanSemanticsInformation-class.html)
    The textual and semantic label information for an [InlineSpan](https://api.flutter.dev/flutter/painting/InlineSpan-class.html). 
[InspectorSelection](https://api.flutter.dev/flutter/widgets/InspectorSelection-class.html)
    Mutable selection state of the inspector. 
[InspectorSerializationDelegate](https://api.flutter.dev/flutter/widgets/InspectorSerializationDelegate-class.html)
    A delegate that configures how a hierarchy of [DiagnosticsNode](https://api.flutter.dev/flutter/foundation/DiagnosticsNode-class.html)s are serialized by the Flutter Inspector. 
[Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html)
    An abstract class representing a particular configuration of an [Action](https://api.flutter.dev/flutter/widgets/Action-class.html). 
[InteractiveViewer](https://api.flutter.dev/flutter/widgets/InteractiveViewer-class.html)
    A widget that enables pan and zoom interactions with its child. 
[Interval](https://api.flutter.dev/flutter/animation/Interval-class.html)
    A curve that is 0.0 until [begin](https://api.flutter.dev/flutter/animation/Interval/begin.html), then [curve](https://api.flutter.dev/flutter/animation/Interval/curve.html)d (according to curve) from 0.0 at [begin](https://api.flutter.dev/flutter/animation/Interval/begin.html) to 1.0 at [end](https://api.flutter.dev/flutter/animation/Interval/end.html), then remains 1.0 past [end](https://api.flutter.dev/flutter/animation/Interval/end.html). 
[IntrinsicColumnWidth](https://api.flutter.dev/flutter/rendering/IntrinsicColumnWidth-class.html)
    Sizes the column according to the intrinsic dimensions of all the cells in that column. 
[IntrinsicHeight](https://api.flutter.dev/flutter/widgets/IntrinsicHeight-class.html)
    A widget that sizes its child to the child's intrinsic height. 
[IntrinsicWidth](https://api.flutter.dev/flutter/widgets/IntrinsicWidth-class.html)
    A widget that sizes its child to the child's maximum intrinsic width. 
[IntTween](https://api.flutter.dev/flutter/animation/IntTween-class.html)
    An interpolation between two integers that rounds. 
[KeepAlive](https://api.flutter.dev/flutter/widgets/KeepAlive-class.html)
    Mark a child as needing to stay alive even when it's in a lazy list that would otherwise remove it. 
[KeepAliveHandle](https://api.flutter.dev/flutter/widgets/KeepAliveHandle-class.html)
    A [Listenable](https://api.flutter.dev/flutter/foundation/Listenable-class.html) which can be manually triggered. 
[KeepAliveNotification](https://api.flutter.dev/flutter/widgets/KeepAliveNotification-class.html)
    Indicates that the subtree through which this notification bubbles must be kept alive even if it would normally be discarded as an optimization. 
[Key](https://api.flutter.dev/flutter/foundation/Key-class.html)
    A [Key](https://api.flutter.dev/flutter/foundation/Key-class.html) is an identifier for [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html)s, [Element](https://api.flutter.dev/flutter/widgets/Element-class.html)s and [SemanticsNode](https://api.flutter.dev/flutter/semantics/SemanticsNode-class.html)s. 
[KeyboardInsertedContent](https://api.flutter.dev/flutter/services/KeyboardInsertedContent-class.html)
    A class representing rich content (such as a PNG image) inserted via the system input method. 
[KeyboardListener](https://api.flutter.dev/flutter/widgets/KeyboardListener-class.html)
    A widget that calls a callback whenever the user presses or releases a key on a keyboard. 
[KeyedSubtree](https://api.flutter.dev/flutter/widgets/KeyedSubtree-class.html)
    A widget that builds its child. 
[KeyEvent](https://api.flutter.dev/flutter/services/KeyEvent-class.html)
    Defines the interface for keyboard key events. 
[KeySet](https://api.flutter.dev/flutter/widgets/KeySet-class.html)<T extends [KeyboardKey](https://api.flutter.dev/flutter/services/KeyboardKey-class.html)>
    A set of [KeyboardKey](https://api.flutter.dev/flutter/services/KeyboardKey-class.html)s that can be used as the keys in a [Map](https://api.flutter.dev/flutter/dart-core/Map-class.html). 
[LabeledGlobalKey](https://api.flutter.dev/flutter/widgets/LabeledGlobalKey-class.html)<T extends [State](https://api.flutter.dev/flutter/widgets/State-class.html)<[StatefulWidget](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html)>>
    A global key with a debugging label. 
[LayerLink](https://api.flutter.dev/flutter/rendering/LayerLink-class.html)
    An object that a [LeaderLayer](https://api.flutter.dev/flutter/rendering/LeaderLayer-class.html) can register with. 
[LayoutBuilder](https://api.flutter.dev/flutter/widgets/LayoutBuilder-class.html)
    Builds a widget tree that can depend on the parent widget's size. 
[LayoutChangedNotification](https://api.flutter.dev/flutter/widgets/LayoutChangedNotification-class.html)
    Indicates that the layout of one of the descendants of the object receiving this notification has changed in some way, and that therefore any assumptions about that layout are no longer valid. 
[LayoutId](https://api.flutter.dev/flutter/widgets/LayoutId-class.html)
    Metadata for identifying children in a [CustomMultiChildLayout](https://api.flutter.dev/flutter/widgets/CustomMultiChildLayout-class.html). 
[LeafRenderObjectElement](https://api.flutter.dev/flutter/widgets/LeafRenderObjectElement-class.html)
    An [Element](https://api.flutter.dev/flutter/widgets/Element-class.html) that uses a [LeafRenderObjectWidget](https://api.flutter.dev/flutter/widgets/LeafRenderObjectWidget-class.html) as its configuration. 
[LeafRenderObjectWidget](https://api.flutter.dev/flutter/widgets/LeafRenderObjectWidget-class.html)
    A superclass for RenderObjectWidgets that configure RenderObject subclasses that have no children. 
[LexicalFocusOrder](https://api.flutter.dev/flutter/widgets/LexicalFocusOrder-class.html)
    Can be given to a [FocusTraversalOrder](https://api.flutter.dev/flutter/widgets/FocusTraversalOrder-class.html) widget to use a String to assign a lexical order to a widget subtree that is using a [OrderedTraversalPolicy](https://api.flutter.dev/flutter/widgets/OrderedTraversalPolicy-class.html) to define the order in which widgets should be traversed with the keyboard. 
[LimitedBox](https://api.flutter.dev/flutter/widgets/LimitedBox-class.html)
    A box that limits its size only when it's unconstrained. 
[LinearBorder](https://api.flutter.dev/flutter/painting/LinearBorder-class.html)
    An [OutlinedBorder](https://api.flutter.dev/flutter/painting/OutlinedBorder-class.html) like [BoxBorder](https://api.flutter.dev/flutter/painting/BoxBorder-class.html) that allows one to define a rectangular (box) border in terms of zero to four [LinearBorderEdge](https://api.flutter.dev/flutter/painting/LinearBorderEdge-class.html)s, each of which is rendered as a single line. 
[LinearBorderEdge](https://api.flutter.dev/flutter/painting/LinearBorderEdge-class.html)
    Defines the relative size and alignment of one edge. 
[LinearGradient](https://api.flutter.dev/flutter/painting/LinearGradient-class.html)
    A 2D linear gradient. 
[ListBody](https://api.flutter.dev/flutter/widgets/ListBody-class.html)
    A widget that arranges its children sequentially along a given axis, forcing them to the dimension of the parent in the other axis. 
[Listenable](https://api.flutter.dev/flutter/foundation/Listenable-class.html)
    An object that maintains a list of listeners. 
[ListenableBuilder](https://api.flutter.dev/flutter/widgets/ListenableBuilder-class.html)
    A general-purpose widget for building a widget subtree when a [Listenable](https://api.flutter.dev/flutter/foundation/Listenable-class.html) changes. 
[Listener](https://api.flutter.dev/flutter/widgets/Listener-class.html)
    A widget that calls callbacks in response to common pointer events. 
[ListView](https://api.flutter.dev/flutter/widgets/ListView-class.html)
    A scrollable list of widgets arranged linearly. 
[ListWheelChildBuilderDelegate](https://api.flutter.dev/flutter/widgets/ListWheelChildBuilderDelegate-class.html)
    A delegate that supplies children for [ListWheelScrollView](https://api.flutter.dev/flutter/widgets/ListWheelScrollView-class.html) using a builder callback. 
[ListWheelChildDelegate](https://api.flutter.dev/flutter/widgets/ListWheelChildDelegate-class.html)
    A delegate that supplies children for [ListWheelScrollView](https://api.flutter.dev/flutter/widgets/ListWheelScrollView-class.html). 
[ListWheelChildListDelegate](https://api.flutter.dev/flutter/widgets/ListWheelChildListDelegate-class.html)
    A delegate that supplies children for [ListWheelScrollView](https://api.flutter.dev/flutter/widgets/ListWheelScrollView-class.html) using an explicit list. 
[ListWheelChildLoopingListDelegate](https://api.flutter.dev/flutter/widgets/ListWheelChildLoopingListDelegate-class.html)
    A delegate that supplies infinite children for [ListWheelScrollView](https://api.flutter.dev/flutter/widgets/ListWheelScrollView-class.html) by looping an explicit list. 
[ListWheelElement](https://api.flutter.dev/flutter/widgets/ListWheelElement-class.html)
    Element that supports building children lazily for [ListWheelViewport](https://api.flutter.dev/flutter/widgets/ListWheelViewport-class.html). 
[ListWheelScrollView](https://api.flutter.dev/flutter/widgets/ListWheelScrollView-class.html)
    A box in which children on a wheel can be scrolled. 
[ListWheelViewport](https://api.flutter.dev/flutter/widgets/ListWheelViewport-class.html)
    A viewport showing a subset of children on a wheel. 
[Locale](https://api.flutter.dev/flutter/dart-ui/Locale-class.html)
    An identifier used to select a user's language and formatting preferences. 
[LocalHistoryEntry](https://api.flutter.dev/flutter/widgets/LocalHistoryEntry-class.html)
    An entry in the history of a [LocalHistoryRoute](https://api.flutter.dev/flutter/widgets/LocalHistoryRoute-mixin.html). 
[Localizations](https://api.flutter.dev/flutter/widgets/Localizations-class.html)
    Defines the [Locale](https://api.flutter.dev/flutter/dart-ui/Locale-class.html) for its child and the localized resources that the child depends on. 
[LocalizationsDelegate](https://api.flutter.dev/flutter/widgets/LocalizationsDelegate-class.html)<T>
    A factory for a set of localized resources of type T, to be loaded by a [Localizations](https://api.flutter.dev/flutter/widgets/Localizations-class.html) widget. 
[LocalKey](https://api.flutter.dev/flutter/foundation/LocalKey-class.html)
    A key that is not a [GlobalKey](https://api.flutter.dev/flutter/widgets/GlobalKey-class.html). 
[LogicalKeySet](https://api.flutter.dev/flutter/widgets/LogicalKeySet-class.html)
    A set of [LogicalKeyboardKey](https://api.flutter.dev/flutter/services/LogicalKeyboardKey-class.html)s that can be used as the keys in a map. 
[LongPressDraggable](https://api.flutter.dev/flutter/widgets/LongPressDraggable-class.html)<T extends [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)>
    Makes its child draggable starting from long press. 
[LongPressEndDetails](https://api.flutter.dev/flutter/gestures/LongPressEndDetails-class.html)
    Details for callbacks that use [GestureLongPressEndCallback](https://api.flutter.dev/flutter/gestures/GestureLongPressEndCallback.html). 
[LongPressMoveUpdateDetails](https://api.flutter.dev/flutter/gestures/LongPressMoveUpdateDetails-class.html)
    Details for callbacks that use [GestureLongPressMoveUpdateCallback](https://api.flutter.dev/flutter/gestures/GestureLongPressMoveUpdateCallback.html). 
[LongPressStartDetails](https://api.flutter.dev/flutter/gestures/LongPressStartDetails-class.html)
    Details for callbacks that use [GestureLongPressStartCallback](https://api.flutter.dev/flutter/gestures/GestureLongPressStartCallback.html). 
[LookupBoundary](https://api.flutter.dev/flutter/widgets/LookupBoundary-class.html)
    A lookup boundary controls what entities are visible to descendants of the boundary via the static lookup methods provided by the boundary. 
[MagnifierController](https://api.flutter.dev/flutter/widgets/MagnifierController-class.html)
    [MagnifierController](https://api.flutter.dev/flutter/widgets/MagnifierController-class.html)'s main benefit over holding a raw [OverlayEntry](https://api.flutter.dev/flutter/widgets/OverlayEntry-class.html) is that [MagnifierController](https://api.flutter.dev/flutter/widgets/MagnifierController-class.html) will handle logic around waiting for a magnifier to animate in or out. 
[MagnifierDecoration](https://api.flutter.dev/flutter/widgets/MagnifierDecoration-class.html)
    A decoration for a [RawMagnifier](https://api.flutter.dev/flutter/widgets/RawMagnifier-class.html). 
[MagnifierInfo](https://api.flutter.dev/flutter/widgets/MagnifierInfo-class.html)
    A data class that contains the geometry information of text layouts and selection gestures, used to position magnifiers. 
[MaskFilter](https://api.flutter.dev/flutter/dart-ui/MaskFilter-class.html)
    A mask filter to apply to shapes as they are painted. A mask filter is a function that takes a bitmap of color pixels, and returns another bitmap of color pixels. 
[Matrix4](https://api.flutter.dev/flutter/vector_math_64/Matrix4-class.html)
    4D Matrix. Values are stored in column major order. 
[Matrix4Tween](https://api.flutter.dev/flutter/widgets/Matrix4Tween-class.html)
    An interpolation between two [Matrix4](https://api.flutter.dev/flutter/vector_math_64/Matrix4-class.html)s. 
[MatrixUtils](https://api.flutter.dev/flutter/painting/MatrixUtils-class.html)
    Utility functions for working with matrices. 
[MaxColumnWidth](https://api.flutter.dev/flutter/rendering/MaxColumnWidth-class.html)
    Sizes the column such that it is the size that is the maximum of two column width specifications. 
[MediaQuery](https://api.flutter.dev/flutter/widgets/MediaQuery-class.html)
    Establishes a subtree in which media queries resolve to the given data. 
[MediaQueryData](https://api.flutter.dev/flutter/widgets/MediaQueryData-class.html)
    Information about a piece of media (e.g., a window). 
[MemoryImage](https://api.flutter.dev/flutter/painting/MemoryImage-class.html)
    Decodes the given [Uint8List](https://api.flutter.dev/flutter/dart-typed_data/Uint8List-class.html) buffer as an image, associating it with the given scale. 
[MergeSemantics](https://api.flutter.dev/flutter/widgets/MergeSemantics-class.html)
    A widget that merges the semantics of its descendants. 
[MetaData](https://api.flutter.dev/flutter/widgets/MetaData-class.html)
    Holds opaque meta data in the render tree. 
[MinColumnWidth](https://api.flutter.dev/flutter/rendering/MinColumnWidth-class.html)
    Sizes the column such that it is the size that is the minimum of two column width specifications. 
[ModalBarrier](https://api.flutter.dev/flutter/widgets/ModalBarrier-class.html)
    A widget that prevents the user from interacting with widgets behind itself. 
[ModalRoute](https://api.flutter.dev/flutter/widgets/ModalRoute-class.html)<T>
    A route that blocks interaction with previous routes. 
[MouseCursor](https://api.flutter.dev/flutter/services/MouseCursor-class.html)
    An interface for mouse cursor definitions. 
[MouseRegion](https://api.flutter.dev/flutter/widgets/MouseRegion-class.html)
    A widget that tracks the movement of mice. 
[MultiChildLayoutDelegate](https://api.flutter.dev/flutter/rendering/MultiChildLayoutDelegate-class.html)
    A delegate that controls the layout of multiple children. 
[MultiChildRenderObjectElement](https://api.flutter.dev/flutter/widgets/MultiChildRenderObjectElement-class.html)
    An [Element](https://api.flutter.dev/flutter/widgets/Element-class.html) that uses a [MultiChildRenderObjectWidget](https://api.flutter.dev/flutter/widgets/MultiChildRenderObjectWidget-class.html) as its configuration. 
[MultiChildRenderObjectWidget](https://api.flutter.dev/flutter/widgets/MultiChildRenderObjectWidget-class.html)
    A superclass for [RenderObjectWidget](https://api.flutter.dev/flutter/widgets/RenderObjectWidget-class.html)s that configure [RenderObject](https://api.flutter.dev/flutter/rendering/RenderObject-class.html) subclasses that have a single list of children. (This superclass only provides the storage for that child list, it doesn't actually provide the updating logic.) 
[MultiFrameImageStreamCompleter](https://api.flutter.dev/flutter/painting/MultiFrameImageStreamCompleter-class.html)
    Manages the decoding and scheduling of image frames. 
[MultiSelectableSelectionContainerDelegate](https://api.flutter.dev/flutter/widgets/MultiSelectableSelectionContainerDelegate-class.html)
    An abstract base class for updating multiple selectable children. 
[NavigationToolbar](https://api.flutter.dev/flutter/widgets/NavigationToolbar-class.html)
    [NavigationToolbar](https://api.flutter.dev/flutter/widgets/NavigationToolbar-class.html) is a layout helper to position 3 widgets or groups of widgets along a horizontal axis that's sensible for an application's navigation bar such as in Material Design and in iOS. 
[Navigator](https://api.flutter.dev/flutter/widgets/Navigator-class.html)
    A widget that manages a set of child widgets with a stack discipline. 
[NavigatorObserver](https://api.flutter.dev/flutter/widgets/NavigatorObserver-class.html)
    An interface for observing the behavior of a [Navigator](https://api.flutter.dev/flutter/widgets/Navigator-class.html). 
[NavigatorState](https://api.flutter.dev/flutter/widgets/NavigatorState-class.html)
    The state for a [Navigator](https://api.flutter.dev/flutter/widgets/Navigator-class.html) widget. 
[NestedScrollView](https://api.flutter.dev/flutter/widgets/NestedScrollView-class.html)
    A scrolling view inside of which can be nested other scrolling views, with their scroll positions being intrinsically linked. 
[NestedScrollViewState](https://api.flutter.dev/flutter/widgets/NestedScrollViewState-class.html)
    The [State](https://api.flutter.dev/flutter/widgets/State-class.html) for a [NestedScrollView](https://api.flutter.dev/flutter/widgets/NestedScrollView-class.html). 
[NestedScrollViewViewport](https://api.flutter.dev/flutter/widgets/NestedScrollViewViewport-class.html)
    The [Viewport](https://api.flutter.dev/flutter/widgets/Viewport-class.html) variant used by [NestedScrollView](https://api.flutter.dev/flutter/widgets/NestedScrollView-class.html). 
[NetworkImage](https://api.flutter.dev/flutter/painting/NetworkImage-class.html)
    Fetches the given URL from the network, associating it with the given scale. 
[NeverScrollableScrollPhysics](https://api.flutter.dev/flutter/widgets/NeverScrollableScrollPhysics-class.html)
    Scroll physics that does not allow the user to scroll. 
[NextFocusAction](https://api.flutter.dev/flutter/widgets/NextFocusAction-class.html)
    An [Action](https://api.flutter.dev/flutter/widgets/Action-class.html) that moves the focus to the next focusable node in the focus order. 
[NextFocusIntent](https://api.flutter.dev/flutter/widgets/NextFocusIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) bound to [NextFocusAction](https://api.flutter.dev/flutter/widgets/NextFocusAction-class.html), which moves the focus to the next focusable node in the focus traversal order. 
[NotchedShape](https://api.flutter.dev/flutter/painting/NotchedShape-class.html)
    A shape with a notch in its outline. 
[Notification](https://api.flutter.dev/flutter/widgets/Notification-class.html)
    A notification that can bubble up the widget tree. 
[NotificationListener](https://api.flutter.dev/flutter/widgets/NotificationListener-class.html)<T extends [Notification](https://api.flutter.dev/flutter/widgets/Notification-class.html)>
    A widget that listens for [Notification](https://api.flutter.dev/flutter/widgets/Notification-class.html)s bubbling up the tree. 
[NumericFocusOrder](https://api.flutter.dev/flutter/widgets/NumericFocusOrder-class.html)
    Can be given to a [FocusTraversalOrder](https://api.flutter.dev/flutter/widgets/FocusTraversalOrder-class.html) widget to assign a numerical order to a widget subtree that is using a [OrderedTraversalPolicy](https://api.flutter.dev/flutter/widgets/OrderedTraversalPolicy-class.html) to define the order in which widgets should be traversed with the keyboard. 
[ObjectKey](https://api.flutter.dev/flutter/widgets/ObjectKey-class.html)
    A key that takes its identity from the object used as its value. 
[Offset](https://api.flutter.dev/flutter/dart-ui/Offset-class.html)
    An immutable 2D floating-point offset. 
[Offstage](https://api.flutter.dev/flutter/widgets/Offstage-class.html)
    A widget that lays the child out as if it was in the tree, but without painting anything, without making the child available for hit testing, and without taking any room in the parent. 
[OneFrameImageStreamCompleter](https://api.flutter.dev/flutter/painting/OneFrameImageStreamCompleter-class.html)
    Manages the loading of [dart:ui.Image](https://api.flutter.dev/flutter/dart-ui/Image-class.html) objects for static [ImageStream](https://api.flutter.dev/flutter/painting/ImageStream-class.html)s (those with only one frame). 
[Opacity](https://api.flutter.dev/flutter/widgets/Opacity-class.html)
    A widget that makes its child partially transparent. 
[OrderedTraversalPolicy](https://api.flutter.dev/flutter/widgets/OrderedTraversalPolicy-class.html)
    A [FocusTraversalPolicy](https://api.flutter.dev/flutter/widgets/FocusTraversalPolicy-class.html) that orders nodes by an explicit order that resides in the nearest [FocusTraversalOrder](https://api.flutter.dev/flutter/widgets/FocusTraversalOrder-class.html) widget ancestor. 
[OrientationBuilder](https://api.flutter.dev/flutter/widgets/OrientationBuilder-class.html)
    Builds a widget tree that can depend on the parent widget's orientation (distinct from the device orientation). 
[OutlinedBorder](https://api.flutter.dev/flutter/painting/OutlinedBorder-class.html)
    A ShapeBorder that draws an outline with the width and color specified by [side](https://api.flutter.dev/flutter/painting/OutlinedBorder/side.html). 
[OvalBorder](https://api.flutter.dev/flutter/painting/OvalBorder-class.html)
    A border that fits an elliptical shape. 
[OverflowBar](https://api.flutter.dev/flutter/widgets/OverflowBar-class.html)
    A widget that lays out its [children](https://api.flutter.dev/flutter/widgets/MultiChildRenderObjectWidget/children.html) in a row unless they "overflow" the available horizontal space, in which case it lays them out in a column instead. 
[OverflowBox](https://api.flutter.dev/flutter/widgets/OverflowBox-class.html)
    A widget that imposes different constraints on its child than it gets from its parent, possibly allowing the child to overflow the parent. 
[Overlay](https://api.flutter.dev/flutter/widgets/Overlay-class.html)
    A stack of entries that can be managed independently. 
[OverlayEntry](https://api.flutter.dev/flutter/widgets/OverlayEntry-class.html)
    A place in an [Overlay](https://api.flutter.dev/flutter/widgets/Overlay-class.html) that can contain a widget. 
[OverlayPortal](https://api.flutter.dev/flutter/widgets/OverlayPortal-class.html)
    A widget that renders its overlay child on an [Overlay](https://api.flutter.dev/flutter/widgets/Overlay-class.html). 
[OverlayPortalController](https://api.flutter.dev/flutter/widgets/OverlayPortalController-class.html)
    A class to show, hide and bring to top an [OverlayPortal](https://api.flutter.dev/flutter/widgets/OverlayPortal-class.html)'s overlay child in the target [Overlay](https://api.flutter.dev/flutter/widgets/Overlay-class.html). 
[OverlayRoute](https://api.flutter.dev/flutter/widgets/OverlayRoute-class.html)<T>
    A route that displays widgets in the [Navigator](https://api.flutter.dev/flutter/widgets/Navigator-class.html)'s [Overlay](https://api.flutter.dev/flutter/widgets/Overlay-class.html). 
[OverlayState](https://api.flutter.dev/flutter/widgets/OverlayState-class.html)
    The current state of an [Overlay](https://api.flutter.dev/flutter/widgets/Overlay-class.html). 
[OverscrollIndicatorNotification](https://api.flutter.dev/flutter/widgets/OverscrollIndicatorNotification-class.html)
    A notification that either a [GlowingOverscrollIndicator](https://api.flutter.dev/flutter/widgets/GlowingOverscrollIndicator-class.html) or a [StretchingOverscrollIndicator](https://api.flutter.dev/flutter/widgets/StretchingOverscrollIndicator-class.html) will start showing an overscroll indication. 
[OverscrollNotification](https://api.flutter.dev/flutter/widgets/OverscrollNotification-class.html)
    A notification that a [Scrollable](https://api.flutter.dev/flutter/widgets/Scrollable-class.html) widget has not changed its scroll position because the change would have caused its scroll position to go outside of its scroll bounds. 
[Padding](https://api.flutter.dev/flutter/widgets/Padding-class.html)
    A widget that insets its child by the given padding. 
[Page](https://api.flutter.dev/flutter/widgets/Page-class.html)<T>
    Describes the configuration of a [Route](https://api.flutter.dev/flutter/widgets/Route-class.html). 
[PageController](https://api.flutter.dev/flutter/widgets/PageController-class.html)
    A controller for [PageView](https://api.flutter.dev/flutter/widgets/PageView-class.html). 
[PageMetrics](https://api.flutter.dev/flutter/widgets/PageMetrics-class.html)
    Metrics for a [PageView](https://api.flutter.dev/flutter/widgets/PageView-class.html). 
[PageRoute](https://api.flutter.dev/flutter/widgets/PageRoute-class.html)<T>
    A modal route that replaces the entire screen. 
[PageRouteBuilder](https://api.flutter.dev/flutter/widgets/PageRouteBuilder-class.html)<T>
    A utility class for defining one-off page routes in terms of callbacks. 
[PageScrollPhysics](https://api.flutter.dev/flutter/widgets/PageScrollPhysics-class.html)
    Scroll physics used by a [PageView](https://api.flutter.dev/flutter/widgets/PageView-class.html). 
[PageStorage](https://api.flutter.dev/flutter/widgets/PageStorage-class.html)
    Establish a subtree in which widgets can opt into persisting states after being destroyed. 
[PageStorageBucket](https://api.flutter.dev/flutter/widgets/PageStorageBucket-class.html)
    A storage bucket associated with a page in an app. 
[PageStorageKey](https://api.flutter.dev/flutter/widgets/PageStorageKey-class.html)<T>
    A key can be used to persist the widget state in storage after the destruction and will be restored when recreated. 
[PageView](https://api.flutter.dev/flutter/widgets/PageView-class.html)
    A scrollable list that works page by page. 
[Paint](https://api.flutter.dev/flutter/dart-ui/Paint-class.html)
    A description of the style to use when drawing on a [Canvas](https://api.flutter.dev/flutter/dart-ui/Canvas-class.html). 
[PaintingContext](https://api.flutter.dev/flutter/rendering/PaintingContext-class.html)
    A place to paint. 
[ParametricCurve](https://api.flutter.dev/flutter/animation/ParametricCurve-class.html)<T>
    An abstract class providing an interface for evaluating a parametric curve. 
[ParentDataElement](https://api.flutter.dev/flutter/widgets/ParentDataElement-class.html)<T extends [ParentData](https://api.flutter.dev/flutter/rendering/ParentData-class.html)>
    An [Element](https://api.flutter.dev/flutter/widgets/Element-class.html) that uses a [ParentDataWidget](https://api.flutter.dev/flutter/widgets/ParentDataWidget-class.html) as its configuration. 
[ParentDataWidget](https://api.flutter.dev/flutter/widgets/ParentDataWidget-class.html)<T extends [ParentData](https://api.flutter.dev/flutter/rendering/ParentData-class.html)>
    Base class for widgets that hook [ParentData](https://api.flutter.dev/flutter/rendering/ParentData-class.html) information to children of [RenderObjectWidget](https://api.flutter.dev/flutter/widgets/RenderObjectWidget-class.html)s. 
[PasteTextIntent](https://api.flutter.dev/flutter/widgets/PasteTextIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) to paste text from [Clipboard](https://api.flutter.dev/flutter/services/Clipboard-class.html) to the field. 
[Path](https://api.flutter.dev/flutter/dart-ui/Path-class.html)
    A complex, one-dimensional subset of a plane. 
[PerformanceOverlay](https://api.flutter.dev/flutter/widgets/PerformanceOverlay-class.html)
    Displays performance statistics. 
[PhysicalModel](https://api.flutter.dev/flutter/widgets/PhysicalModel-class.html)
    A widget representing a physical layer that clips its children to a shape. 
[PhysicalShape](https://api.flutter.dev/flutter/widgets/PhysicalShape-class.html)
    A widget representing a physical layer that clips its children to a path. 
[Placeholder](https://api.flutter.dev/flutter/widgets/Placeholder-class.html)
    A widget that draws a box that represents where other widgets will one day be added. 
[PlaceholderDimensions](https://api.flutter.dev/flutter/painting/PlaceholderDimensions-class.html)
    Holds the [Size](https://api.flutter.dev/flutter/dart-ui/Size-class.html) and baseline required to represent the dimensions of a placeholder in text. 
[PlaceholderSpan](https://api.flutter.dev/flutter/painting/PlaceholderSpan-class.html)
    An immutable placeholder that is embedded inline within text. 
[PlatformMenu](https://api.flutter.dev/flutter/widgets/PlatformMenu-class.html)
    A class for representing menu items that have child submenus. 
[PlatformMenuBar](https://api.flutter.dev/flutter/widgets/PlatformMenuBar-class.html)
    A menu bar that uses the platform's native APIs to construct and render a menu described by a [PlatformMenu](https://api.flutter.dev/flutter/widgets/PlatformMenu-class.html)/[PlatformMenuItem](https://api.flutter.dev/flutter/widgets/PlatformMenuItem-class.html) hierarchy. 
[PlatformMenuDelegate](https://api.flutter.dev/flutter/widgets/PlatformMenuDelegate-class.html)
    An abstract delegate class that can be used to set [WidgetsBinding.platformMenuDelegate](https://api.flutter.dev/flutter/widgets/WidgetsBinding/platformMenuDelegate.html) to provide for managing platform menus. 
[PlatformMenuItem](https://api.flutter.dev/flutter/widgets/PlatformMenuItem-class.html)
    A class for [PlatformMenuItem](https://api.flutter.dev/flutter/widgets/PlatformMenuItem-class.html)s that do not have submenus (as a [PlatformMenu](https://api.flutter.dev/flutter/widgets/PlatformMenu-class.html) would), but can be selected. 
[PlatformMenuItemGroup](https://api.flutter.dev/flutter/widgets/PlatformMenuItemGroup-class.html)
    A class that groups other menu items into sections delineated by dividers. 
[PlatformProvidedMenuItem](https://api.flutter.dev/flutter/widgets/PlatformProvidedMenuItem-class.html)
    A class that represents a menu item that is provided by the platform. 
[PlatformRouteInformationProvider](https://api.flutter.dev/flutter/widgets/PlatformRouteInformationProvider-class.html)
    The route information provider that propagates the platform route information changes. 
[PlatformSelectableRegionContextMenu](https://api.flutter.dev/flutter/widgets/PlatformSelectableRegionContextMenu-class.html)
    A widget that provides native selection context menu for its child subtree. 
[PlatformViewCreationParams](https://api.flutter.dev/flutter/widgets/PlatformViewCreationParams-class.html)
    The parameters used to create a [PlatformViewController](https://api.flutter.dev/flutter/services/PlatformViewController-class.html). 
[PlatformViewLink](https://api.flutter.dev/flutter/widgets/PlatformViewLink-class.html)
    Links a platform view with the Flutter framework. 
[PlatformViewSurface](https://api.flutter.dev/flutter/widgets/PlatformViewSurface-class.html)
    Integrates a platform view with Flutter's compositor, touch, and semantics subsystems. 
[PointerCancelEvent](https://api.flutter.dev/flutter/gestures/PointerCancelEvent-class.html)
    The input from the pointer is no longer directed towards this receiver. 
[PointerDownEvent](https://api.flutter.dev/flutter/gestures/PointerDownEvent-class.html)
    The pointer has made contact with the device. 
[PointerEvent](https://api.flutter.dev/flutter/gestures/PointerEvent-class.html)
    Base class for touch, stylus, or mouse events. 
[PointerMoveEvent](https://api.flutter.dev/flutter/gestures/PointerMoveEvent-class.html)
    The pointer has moved with respect to the device while the pointer is in contact with the device. 
[PointerUpEvent](https://api.flutter.dev/flutter/gestures/PointerUpEvent-class.html)
    The pointer has stopped making contact with the device. 
[PopupRoute](https://api.flutter.dev/flutter/widgets/PopupRoute-class.html)<T>
    A modal route that overlays a widget over the current route. 
[Positioned](https://api.flutter.dev/flutter/widgets/Positioned-class.html)
    A widget that controls where a child of a [Stack](https://api.flutter.dev/flutter/widgets/Stack-class.html) is positioned. 
[PositionedDirectional](https://api.flutter.dev/flutter/widgets/PositionedDirectional-class.html)
    A widget that controls where a child of a [Stack](https://api.flutter.dev/flutter/widgets/Stack-class.html) is positioned without committing to a specific [TextDirection](https://api.flutter.dev/flutter/dart-ui/TextDirection.html). 
[PositionedTransition](https://api.flutter.dev/flutter/widgets/PositionedTransition-class.html)
    Animated version of [Positioned](https://api.flutter.dev/flutter/widgets/Positioned-class.html) which takes a specific [Animation<RelativeRect>](https://api.flutter.dev/flutter/animation/Animation-class.html) to transition the child's position from a start position to an end position over the lifetime of the animation. 
[PreferredSize](https://api.flutter.dev/flutter/widgets/PreferredSize-class.html)
    A widget with a preferred size. 
[PreferredSizeWidget](https://api.flutter.dev/flutter/widgets/PreferredSizeWidget-class.html)
    An interface for widgets that can return the size this widget would prefer if it were otherwise unconstrained. 
[PreviousFocusAction](https://api.flutter.dev/flutter/widgets/PreviousFocusAction-class.html)
    An [Action](https://api.flutter.dev/flutter/widgets/Action-class.html) that moves the focus to the previous focusable node in the focus order. 
[PreviousFocusIntent](https://api.flutter.dev/flutter/widgets/PreviousFocusIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) bound to [PreviousFocusAction](https://api.flutter.dev/flutter/widgets/PreviousFocusAction-class.html), which moves the focus to the previous focusable node in the focus traversal order. 
[PrimaryScrollController](https://api.flutter.dev/flutter/widgets/PrimaryScrollController-class.html)
    Associates a [ScrollController](https://api.flutter.dev/flutter/widgets/ScrollController-class.html) with a subtree. 
[PrioritizedAction](https://api.flutter.dev/flutter/widgets/PrioritizedAction-class.html)
    An [Action](https://api.flutter.dev/flutter/widgets/Action-class.html) that iterates through a list of [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html)s, invoking the first that is enabled. 
[PrioritizedIntents](https://api.flutter.dev/flutter/widgets/PrioritizedIntents-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) that evaluates a series of specified [orderedIntents](https://api.flutter.dev/flutter/widgets/PrioritizedIntents/orderedIntents.html) for execution. 
[ProxyAnimation](https://api.flutter.dev/flutter/animation/ProxyAnimation-class.html)
    An animation that is a proxy for another animation. 
[ProxyElement](https://api.flutter.dev/flutter/widgets/ProxyElement-class.html)
    An [Element](https://api.flutter.dev/flutter/widgets/Element-class.html) that uses a [ProxyWidget](https://api.flutter.dev/flutter/widgets/ProxyWidget-class.html) as its configuration. 
[ProxyWidget](https://api.flutter.dev/flutter/widgets/ProxyWidget-class.html)
    A widget that has a child widget provided to it, instead of building a new widget. 
[RadialGradient](https://api.flutter.dev/flutter/painting/RadialGradient-class.html)
    A 2D radial gradient. 
[Radius](https://api.flutter.dev/flutter/dart-ui/Radius-class.html)
    A radius for either circular or elliptical shapes. 
[RangeMaintainingScrollPhysics](https://api.flutter.dev/flutter/widgets/RangeMaintainingScrollPhysics-class.html)
    Scroll physics that attempt to keep the scroll position in range when the contents change dimensions suddenly. 
[RawAutocomplete](https://api.flutter.dev/flutter/widgets/RawAutocomplete-class.html)<T extends [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)>
    A widget for helping the user make a selection by entering some text and choosing from among a list of options. 
[RawDialogRoute](https://api.flutter.dev/flutter/widgets/RawDialogRoute-class.html)<T>
    A general dialog route which allows for customization of the dialog popup. 
[RawGestureDetector](https://api.flutter.dev/flutter/widgets/RawGestureDetector-class.html)
    A widget that detects gestures described by the given gesture factories. 
[RawGestureDetectorState](https://api.flutter.dev/flutter/widgets/RawGestureDetectorState-class.html)
    State for a [RawGestureDetector](https://api.flutter.dev/flutter/widgets/RawGestureDetector-class.html). 
[RawImage](https://api.flutter.dev/flutter/widgets/RawImage-class.html)
    A widget that displays a [dart:ui.Image](https://api.flutter.dev/flutter/dart-ui/Image-class.html) directly. 
[RawKeyboardListener](https://api.flutter.dev/flutter/widgets/RawKeyboardListener-class.html)
    A widget that calls a callback whenever the user presses or releases a key on a keyboard. 
[RawKeyEvent](https://api.flutter.dev/flutter/services/RawKeyEvent-class.html)
    Defines the interface for raw key events. 
[RawMagnifier](https://api.flutter.dev/flutter/widgets/RawMagnifier-class.html)
    A common base class for magnifiers. 
[RawScrollbar](https://api.flutter.dev/flutter/widgets/RawScrollbar-class.html)
    An extendable base class for building scrollbars that fade in and out. 
[RawScrollbarState](https://api.flutter.dev/flutter/widgets/RawScrollbarState-class.html)<T extends [RawScrollbar](https://api.flutter.dev/flutter/widgets/RawScrollbar-class.html)>
    The state for a [RawScrollbar](https://api.flutter.dev/flutter/widgets/RawScrollbar-class.html) widget, also shared by the [Scrollbar](https://api.flutter.dev/flutter/material/Scrollbar-class.html) and [CupertinoScrollbar](https://api.flutter.dev/flutter/cupertino/CupertinoScrollbar-class.html) widgets. 
[ReadingOrderTraversalPolicy](https://api.flutter.dev/flutter/widgets/ReadingOrderTraversalPolicy-class.html)
    Traverses the focus order in "reading order". 
[Rect](https://api.flutter.dev/flutter/dart-ui/Rect-class.html)
    An immutable, 2D, axis-aligned, floating-point rectangle whose coordinates are relative to a given origin. 
[RectTween](https://api.flutter.dev/flutter/animation/RectTween-class.html)
    An interpolation between two rectangles. 
[RedoTextIntent](https://api.flutter.dev/flutter/widgets/RedoTextIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) that represents a user interaction that attempts to go back to the previous editing state. 
[RelativePositionedTransition](https://api.flutter.dev/flutter/widgets/RelativePositionedTransition-class.html)
    Animated version of [Positioned](https://api.flutter.dev/flutter/widgets/Positioned-class.html) which transitions the child's position based on the value of [rect](https://api.flutter.dev/flutter/widgets/RelativePositionedTransition/rect.html) relative to a bounding box with the specified [size](https://api.flutter.dev/flutter/widgets/RelativePositionedTransition/size.html). 
[RelativeRect](https://api.flutter.dev/flutter/rendering/RelativeRect-class.html)
    An immutable 2D, axis-aligned, floating-point rectangle whose coordinates are given relative to another rectangle's edges, known as the container. Since the dimensions of the rectangle are relative to those of the container, this class has no width and height members. To determine the width or height of the rectangle, convert it to a [Rect](https://api.flutter.dev/flutter/dart-ui/Rect-class.html) using [toRect()](https://api.flutter.dev/flutter/rendering/RelativeRect/toRect.html) (passing the container's own Rect), and then examine that object. 
[RelativeRectTween](https://api.flutter.dev/flutter/widgets/RelativeRectTween-class.html)
    An interpolation between two relative rects. 
[RenderBox](https://api.flutter.dev/flutter/rendering/RenderBox-class.html)
    A render object in a 2D Cartesian coordinate system. 
[RenderNestedScrollViewViewport](https://api.flutter.dev/flutter/widgets/RenderNestedScrollViewViewport-class.html)
    The [RenderViewport](https://api.flutter.dev/flutter/rendering/RenderViewport-class.html) variant used by [NestedScrollView](https://api.flutter.dev/flutter/widgets/NestedScrollView-class.html). 
[RenderObject](https://api.flutter.dev/flutter/rendering/RenderObject-class.html)
    An object in the render tree. 
[RenderObjectElement](https://api.flutter.dev/flutter/widgets/RenderObjectElement-class.html)
    An [Element](https://api.flutter.dev/flutter/widgets/Element-class.html) that uses a [RenderObjectWidget](https://api.flutter.dev/flutter/widgets/RenderObjectWidget-class.html) as its configuration. 
[RenderObjectToWidgetAdapter](https://api.flutter.dev/flutter/widgets/RenderObjectToWidgetAdapter-class.html)<T extends [RenderObject](https://api.flutter.dev/flutter/rendering/RenderObject-class.html)>
    A bridge from a [RenderObject](https://api.flutter.dev/flutter/rendering/RenderObject-class.html) to an [Element](https://api.flutter.dev/flutter/widgets/Element-class.html) tree. 
[RenderObjectToWidgetElement](https://api.flutter.dev/flutter/widgets/RenderObjectToWidgetElement-class.html)<T extends [RenderObject](https://api.flutter.dev/flutter/rendering/RenderObject-class.html)>
    The root of the element tree that is hosted by a [RenderObject](https://api.flutter.dev/flutter/rendering/RenderObject-class.html). 
[RenderObjectWidget](https://api.flutter.dev/flutter/widgets/RenderObjectWidget-class.html)
    RenderObjectWidgets provide the configuration for [RenderObjectElement](https://api.flutter.dev/flutter/widgets/RenderObjectElement-class.html)s, which wrap [RenderObject](https://api.flutter.dev/flutter/rendering/RenderObject-class.html)s, which provide the actual rendering of the application. 
[RenderSemanticsGestureHandler](https://api.flutter.dev/flutter/rendering/RenderSemanticsGestureHandler-class.html)
    Listens for the specified gestures from the semantics server (e.g. an accessibility tool). 
[RenderSliverOverlapAbsorber](https://api.flutter.dev/flutter/widgets/RenderSliverOverlapAbsorber-class.html)
    A sliver that wraps another, forcing its layout extent to be treated as overlap. 
[RenderSliverOverlapInjector](https://api.flutter.dev/flutter/widgets/RenderSliverOverlapInjector-class.html)
    A sliver that has a sliver geometry based on the values stored in a [SliverOverlapAbsorberHandle](https://api.flutter.dev/flutter/widgets/SliverOverlapAbsorberHandle-class.html). 
[RenderTapRegion](https://api.flutter.dev/flutter/widgets/RenderTapRegion-class.html)
    A render object that defines a region that can detect taps inside or outside of itself and any group of regions it belongs to, without participating in the [gesture disambiguation](https://flutter.dev/gestures/#gesture-disambiguation) system. 
[RenderTapRegionSurface](https://api.flutter.dev/flutter/widgets/RenderTapRegionSurface-class.html)
    A render object that provides notification of a tap inside or outside of a set of registered regions, without participating in the [gesture disambiguation](https://flutter.dev/gestures/#gesture-disambiguation) system. 
[ReorderableDelayedDragStartListener](https://api.flutter.dev/flutter/widgets/ReorderableDelayedDragStartListener-class.html)
    A wrapper widget that will recognize the start of a drag operation by looking for a long press event. Once it is recognized, it will start a drag operation on the wrapped item in the reorderable list. 
[ReorderableDragStartListener](https://api.flutter.dev/flutter/widgets/ReorderableDragStartListener-class.html)
    A wrapper widget that will recognize the start of a drag on the wrapped widget by a [PointerDownEvent](https://api.flutter.dev/flutter/gestures/PointerDownEvent-class.html), and immediately initiate dragging the wrapped item to a new location in a reorderable list. 
[ReorderableList](https://api.flutter.dev/flutter/widgets/ReorderableList-class.html)
    A scrolling container that allows the user to interactively reorder the list items. 
[ReorderableListState](https://api.flutter.dev/flutter/widgets/ReorderableListState-class.html)
    The state for a list that allows the user to interactively reorder the list items. 
[RepaintBoundary](https://api.flutter.dev/flutter/widgets/RepaintBoundary-class.html)
    A widget that creates a separate display list for its child. 
[ReplaceTextIntent](https://api.flutter.dev/flutter/widgets/ReplaceTextIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) that represents a user interaction that attempts to modify the current [TextEditingValue](https://api.flutter.dev/flutter/services/TextEditingValue-class.html) in an input field. 
[RequestFocusAction](https://api.flutter.dev/flutter/widgets/RequestFocusAction-class.html)
    An [Action](https://api.flutter.dev/flutter/widgets/Action-class.html) that requests the focus on the node it is given in its [RequestFocusIntent](https://api.flutter.dev/flutter/widgets/RequestFocusIntent-class.html). 
[RequestFocusIntent](https://api.flutter.dev/flutter/widgets/RequestFocusIntent-class.html)
    An intent for use with the [RequestFocusAction](https://api.flutter.dev/flutter/widgets/RequestFocusAction-class.html), which supplies the [FocusNode](https://api.flutter.dev/flutter/widgets/FocusNode-class.html) that should be focused. 
[ResizeImage](https://api.flutter.dev/flutter/painting/ResizeImage-class.html)
    Instructs Flutter to decode the image at the specified dimensions instead of at its native size. 
[ResizeImageKey](https://api.flutter.dev/flutter/painting/ResizeImageKey-class.html)
    Key used internally by [ResizeImage](https://api.flutter.dev/flutter/painting/ResizeImage-class.html). 
[RestorableBool](https://api.flutter.dev/flutter/widgets/RestorableBool-class.html)
    A [RestorableProperty](https://api.flutter.dev/flutter/widgets/RestorableProperty-class.html) that knows how to store and restore a [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html). 
[RestorableBoolN](https://api.flutter.dev/flutter/widgets/RestorableBoolN-class.html)
    A [RestorableProperty](https://api.flutter.dev/flutter/widgets/RestorableProperty-class.html) that knows how to store and restore a [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) that is nullable. 
[RestorableChangeNotifier](https://api.flutter.dev/flutter/widgets/RestorableChangeNotifier-class.html)<T extends [ChangeNotifier](https://api.flutter.dev/flutter/foundation/ChangeNotifier-class.html)>
    A base class for creating a [RestorableProperty](https://api.flutter.dev/flutter/widgets/RestorableProperty-class.html) that stores and restores a [ChangeNotifier](https://api.flutter.dev/flutter/foundation/ChangeNotifier-class.html). 
[RestorableDateTime](https://api.flutter.dev/flutter/widgets/RestorableDateTime-class.html)
    A [RestorableValue](https://api.flutter.dev/flutter/widgets/RestorableValue-class.html) that knows how to save and restore [DateTime](https://api.flutter.dev/flutter/dart-core/DateTime-class.html). 
[RestorableDateTimeN](https://api.flutter.dev/flutter/widgets/RestorableDateTimeN-class.html)
    A [RestorableValue](https://api.flutter.dev/flutter/widgets/RestorableValue-class.html) that knows how to save and restore [DateTime](https://api.flutter.dev/flutter/dart-core/DateTime-class.html) that is nullable. 
[RestorableDouble](https://api.flutter.dev/flutter/widgets/RestorableDouble-class.html)
    A [RestorableProperty](https://api.flutter.dev/flutter/widgets/RestorableProperty-class.html) that knows how to store and restore a [double](https://api.flutter.dev/flutter/dart-core/double-class.html). 
[RestorableDoubleN](https://api.flutter.dev/flutter/widgets/RestorableDoubleN-class.html)
    A [RestorableProperty](https://api.flutter.dev/flutter/widgets/RestorableProperty-class.html) that knows how to store and restore a [double](https://api.flutter.dev/flutter/dart-core/double-class.html) that is nullable. 
[RestorableEnum](https://api.flutter.dev/flutter/widgets/RestorableEnum-class.html)<T extends [Enum](https://api.flutter.dev/flutter/dart-core/Enum-class.html)>
    A [RestorableProperty](https://api.flutter.dev/flutter/widgets/RestorableProperty-class.html) that knows how to store and restore an [Enum](https://api.flutter.dev/flutter/dart-core/Enum-class.html) type. 
[RestorableEnumN](https://api.flutter.dev/flutter/widgets/RestorableEnumN-class.html)<T extends [Enum](https://api.flutter.dev/flutter/dart-core/Enum-class.html)>
    A [RestorableProperty](https://api.flutter.dev/flutter/widgets/RestorableProperty-class.html) that knows how to store and restore a nullable [Enum](https://api.flutter.dev/flutter/dart-core/Enum-class.html) type. 
[RestorableInt](https://api.flutter.dev/flutter/widgets/RestorableInt-class.html)
    A [RestorableProperty](https://api.flutter.dev/flutter/widgets/RestorableProperty-class.html) that knows how to store and restore an [int](https://api.flutter.dev/flutter/dart-core/int-class.html). 
[RestorableIntN](https://api.flutter.dev/flutter/widgets/RestorableIntN-class.html)
    A [RestorableProperty](https://api.flutter.dev/flutter/widgets/RestorableProperty-class.html) that knows how to store and restore an [int](https://api.flutter.dev/flutter/dart-core/int-class.html) that is nullable. 
[RestorableListenable](https://api.flutter.dev/flutter/widgets/RestorableListenable-class.html)<T extends [Listenable](https://api.flutter.dev/flutter/foundation/Listenable-class.html)>
    A base class for creating a [RestorableProperty](https://api.flutter.dev/flutter/widgets/RestorableProperty-class.html) that stores and restores a [Listenable](https://api.flutter.dev/flutter/foundation/Listenable-class.html). 
[RestorableNum](https://api.flutter.dev/flutter/widgets/RestorableNum-class.html)<T extends [num](https://api.flutter.dev/flutter/dart-core/num-class.html)>
    A [RestorableProperty](https://api.flutter.dev/flutter/widgets/RestorableProperty-class.html) that knows how to store and restore a [num](https://api.flutter.dev/flutter/dart-core/num-class.html). 
[RestorableNumN](https://api.flutter.dev/flutter/widgets/RestorableNumN-class.html)<T extends [num](https://api.flutter.dev/flutter/dart-core/num-class.html)?>
    A [RestorableProperty](https://api.flutter.dev/flutter/widgets/RestorableProperty-class.html) that knows how to store and restore a [num](https://api.flutter.dev/flutter/dart-core/num-class.html) that is nullable. 
[RestorableProperty](https://api.flutter.dev/flutter/widgets/RestorableProperty-class.html)<T>
    Manages an object of type T, whose value a [State](https://api.flutter.dev/flutter/widgets/State-class.html) object wants to have restored during state restoration. 
[RestorableRouteFuture](https://api.flutter.dev/flutter/widgets/RestorableRouteFuture-class.html)<T>
    Gives access to a [Route](https://api.flutter.dev/flutter/widgets/Route-class.html) object and its return value that was added to a navigator via one of its "restorable" API methods. 
[RestorableString](https://api.flutter.dev/flutter/widgets/RestorableString-class.html)
    A [RestorableProperty](https://api.flutter.dev/flutter/widgets/RestorableProperty-class.html) that knows how to store and restore a [String](https://api.flutter.dev/flutter/dart-core/String-class.html). 
[RestorableStringN](https://api.flutter.dev/flutter/widgets/RestorableStringN-class.html)
    A [RestorableProperty](https://api.flutter.dev/flutter/widgets/RestorableProperty-class.html) that knows how to store and restore a [String](https://api.flutter.dev/flutter/dart-core/String-class.html) that is nullable. 
[RestorableTextEditingController](https://api.flutter.dev/flutter/widgets/RestorableTextEditingController-class.html)
    A [RestorableProperty](https://api.flutter.dev/flutter/widgets/RestorableProperty-class.html) that knows how to store and restore a [TextEditingController](https://api.flutter.dev/flutter/widgets/TextEditingController-class.html). 
[RestorableValue](https://api.flutter.dev/flutter/widgets/RestorableValue-class.html)<T>
    A [RestorableProperty](https://api.flutter.dev/flutter/widgets/RestorableProperty-class.html) that makes the wrapped value accessible to the owning [State](https://api.flutter.dev/flutter/widgets/State-class.html) object via the [value](https://api.flutter.dev/flutter/widgets/RestorableValue/value.html) getter and setter. 
[RestorationBucket](https://api.flutter.dev/flutter/services/RestorationBucket-class.html)
    A [RestorationBucket](https://api.flutter.dev/flutter/services/RestorationBucket-class.html) holds pieces of the restoration data that a part of the application needs to restore its state. 
[RestorationScope](https://api.flutter.dev/flutter/widgets/RestorationScope-class.html)
    Creates a new scope for restoration IDs used by descendant widgets to claim [RestorationBucket](https://api.flutter.dev/flutter/services/RestorationBucket-class.html)s. 
[ReverseAnimation](https://api.flutter.dev/flutter/animation/ReverseAnimation-class.html)
    An animation that is the reverse of another animation. 
[ReverseTween](https://api.flutter.dev/flutter/animation/ReverseTween-class.html)<T extends [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)?>
    A [Tween](https://api.flutter.dev/flutter/animation/Tween-class.html) that evaluates its [parent](https://api.flutter.dev/flutter/animation/ReverseTween/parent.html) in reverse. 
[RichText](https://api.flutter.dev/flutter/widgets/RichText-class.html)
    A paragraph of rich text. 
[RootBackButtonDispatcher](https://api.flutter.dev/flutter/widgets/RootBackButtonDispatcher-class.html)
    The default implementation of back button dispatcher for the root router. 
[RootRenderObjectElement](https://api.flutter.dev/flutter/widgets/RootRenderObjectElement-class.html)
    Deprecated. Unused in the framework and will be removed in a future version of Flutter. 
[RootRestorationScope](https://api.flutter.dev/flutter/widgets/RootRestorationScope-class.html)
    Inserts a child bucket of [RestorationManager.rootBucket](https://api.flutter.dev/flutter/services/RestorationManager/rootBucket.html) into the widget tree and makes it available to descendants via [RestorationScope.of](https://api.flutter.dev/flutter/widgets/RestorationScope/of.html). 
[RotatedBox](https://api.flutter.dev/flutter/widgets/RotatedBox-class.html)
    A widget that rotates its child by a integral number of quarter turns. 
[RotationTransition](https://api.flutter.dev/flutter/widgets/RotationTransition-class.html)
    Animates the rotation of a widget. 
[RoundedRectangleBorder](https://api.flutter.dev/flutter/painting/RoundedRectangleBorder-class.html)
    A rectangular border with rounded corners. 
[Route](https://api.flutter.dev/flutter/widgets/Route-class.html)<T>
    An abstraction for an entry managed by a [Navigator](https://api.flutter.dev/flutter/widgets/Navigator-class.html). 
[RouteAware](https://api.flutter.dev/flutter/widgets/RouteAware-class.html)
    An interface for objects that are aware of their current [Route](https://api.flutter.dev/flutter/widgets/Route-class.html). 
[RouteInformation](https://api.flutter.dev/flutter/widgets/RouteInformation-class.html)
    A piece of routing information. 
[RouteInformationParser](https://api.flutter.dev/flutter/widgets/RouteInformationParser-class.html)<T>
    A delegate that is used by the [Router](https://api.flutter.dev/flutter/widgets/Router-class.html) widget to parse a route information into a configuration of type T. 
[RouteInformationProvider](https://api.flutter.dev/flutter/widgets/RouteInformationProvider-class.html)
    A route information provider that provides route information for the [Router](https://api.flutter.dev/flutter/widgets/Router-class.html) widget 
[RouteObserver](https://api.flutter.dev/flutter/widgets/RouteObserver-class.html)<R extends [Route](https://api.flutter.dev/flutter/widgets/Route-class.html)>
    A [Navigator](https://api.flutter.dev/flutter/widgets/Navigator-class.html) observer that notifies [RouteAware](https://api.flutter.dev/flutter/widgets/RouteAware-class.html)s of changes to the state of their [Route](https://api.flutter.dev/flutter/widgets/Route-class.html). 
[Router](https://api.flutter.dev/flutter/widgets/Router-class.html)<T>
    The dispatcher for opening and closing pages of an application. 
[RouterConfig](https://api.flutter.dev/flutter/widgets/RouterConfig-class.html)<T>
    A convenient bundle to configure a [Router](https://api.flutter.dev/flutter/widgets/Router-class.html) widget. 
[RouterDelegate](https://api.flutter.dev/flutter/widgets/RouterDelegate-class.html)<T>
    A delegate that is used by the [Router](https://api.flutter.dev/flutter/widgets/Router-class.html) widget to build and configure a navigating widget. 
[RouteSettings](https://api.flutter.dev/flutter/widgets/RouteSettings-class.html)
    Data that might be useful in constructing a [Route](https://api.flutter.dev/flutter/widgets/Route-class.html). 
[RouteTransitionRecord](https://api.flutter.dev/flutter/widgets/RouteTransitionRecord-class.html)
    A [Route](https://api.flutter.dev/flutter/widgets/Route-class.html) wrapper interface that can be staged for [TransitionDelegate](https://api.flutter.dev/flutter/widgets/TransitionDelegate-class.html) to decide how its underlying [Route](https://api.flutter.dev/flutter/widgets/Route-class.html) should transition on or off screen. 
[Row](https://api.flutter.dev/flutter/widgets/Row-class.html)
    A widget that displays its children in a horizontal array. 
[RRect](https://api.flutter.dev/flutter/dart-ui/RRect-class.html)
    An immutable rounded rectangle with the custom radii for all four corners. 
[RSTransform](https://api.flutter.dev/flutter/dart-ui/RSTransform-class.html)
    A transform consisting of a translation, a rotation, and a uniform scale. 
[SafeArea](https://api.flutter.dev/flutter/widgets/SafeArea-class.html)
    A widget that insets its child by sufficient padding to avoid intrusions by the operating system. 
[SawTooth](https://api.flutter.dev/flutter/animation/SawTooth-class.html)
    A sawtooth curve that repeats a given number of times over the unit interval. 
[ScaleEndDetails](https://api.flutter.dev/flutter/gestures/ScaleEndDetails-class.html)
    Details for [GestureScaleEndCallback](https://api.flutter.dev/flutter/gestures/GestureScaleEndCallback.html). 
[ScaleStartDetails](https://api.flutter.dev/flutter/gestures/ScaleStartDetails-class.html)
    Details for [GestureScaleStartCallback](https://api.flutter.dev/flutter/gestures/GestureScaleStartCallback.html). 
[ScaleTransition](https://api.flutter.dev/flutter/widgets/ScaleTransition-class.html)
    Animates the scale of a transformed widget. 
[ScaleUpdateDetails](https://api.flutter.dev/flutter/gestures/ScaleUpdateDetails-class.html)
    Details for [GestureScaleUpdateCallback](https://api.flutter.dev/flutter/gestures/GestureScaleUpdateCallback.html). 
[Scrollable](https://api.flutter.dev/flutter/widgets/Scrollable-class.html)
    A widget that scrolls. 
[ScrollableDetails](https://api.flutter.dev/flutter/widgets/ScrollableDetails-class.html)
    Describes the aspects of a Scrollable widget to inform inherited widgets like [ScrollBehavior](https://api.flutter.dev/flutter/widgets/ScrollBehavior-class.html) for decorating. 
[ScrollableState](https://api.flutter.dev/flutter/widgets/ScrollableState-class.html)
    State object for a [Scrollable](https://api.flutter.dev/flutter/widgets/Scrollable-class.html) widget. 
[ScrollAction](https://api.flutter.dev/flutter/widgets/ScrollAction-class.html)
    An [Action](https://api.flutter.dev/flutter/widgets/Action-class.html) that scrolls the [Scrollable](https://api.flutter.dev/flutter/widgets/Scrollable-class.html) that encloses the current [primaryFocus](https://api.flutter.dev/flutter/widgets/primaryFocus.html) by the amount configured in the [ScrollIntent](https://api.flutter.dev/flutter/widgets/ScrollIntent-class.html) given to it. 
[ScrollActivity](https://api.flutter.dev/flutter/widgets/ScrollActivity-class.html)
    Base class for scrolling activities like dragging and flinging. 
[ScrollActivityDelegate](https://api.flutter.dev/flutter/widgets/ScrollActivityDelegate-class.html)
    A backend for a [ScrollActivity](https://api.flutter.dev/flutter/widgets/ScrollActivity-class.html). 
[ScrollAwareImageProvider](https://api.flutter.dev/flutter/widgets/ScrollAwareImageProvider-class.html)<T extends [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)>
    An [ImageProvider](https://api.flutter.dev/flutter/painting/ImageProvider-class.html) that makes use of [Scrollable.recommendDeferredLoadingForContext](https://api.flutter.dev/flutter/widgets/Scrollable/recommendDeferredLoadingForContext.html) to avoid loading images when rapidly scrolling. 
[ScrollbarPainter](https://api.flutter.dev/flutter/widgets/ScrollbarPainter-class.html)
    Paints a scrollbar's track and thumb. 
[ScrollBehavior](https://api.flutter.dev/flutter/widgets/ScrollBehavior-class.html)
    Describes how [Scrollable](https://api.flutter.dev/flutter/widgets/Scrollable-class.html) widgets should behave. 
[ScrollConfiguration](https://api.flutter.dev/flutter/widgets/ScrollConfiguration-class.html)
    Controls how [Scrollable](https://api.flutter.dev/flutter/widgets/Scrollable-class.html) widgets behave in a subtree. 
[ScrollContext](https://api.flutter.dev/flutter/widgets/ScrollContext-class.html)
    An interface that [Scrollable](https://api.flutter.dev/flutter/widgets/Scrollable-class.html) widgets implement in order to use [ScrollPosition](https://api.flutter.dev/flutter/widgets/ScrollPosition-class.html). 
[ScrollController](https://api.flutter.dev/flutter/widgets/ScrollController-class.html)
    Controls a scrollable widget. 
[ScrollDragController](https://api.flutter.dev/flutter/widgets/ScrollDragController-class.html)
    Scrolls a scroll view as the user drags their finger across the screen. 
[ScrollEndNotification](https://api.flutter.dev/flutter/widgets/ScrollEndNotification-class.html)
    A notification that a [Scrollable](https://api.flutter.dev/flutter/widgets/Scrollable-class.html) widget has stopped scrolling. 
[ScrollHoldController](https://api.flutter.dev/flutter/widgets/ScrollHoldController-class.html)
    Interface for holding a [Scrollable](https://api.flutter.dev/flutter/widgets/Scrollable-class.html) stationary. 
[ScrollIncrementDetails](https://api.flutter.dev/flutter/widgets/ScrollIncrementDetails-class.html)
    A details object that describes the type of scroll increment being requested of a [ScrollIncrementCalculator](https://api.flutter.dev/flutter/widgets/ScrollIncrementCalculator.html) function, as well as the current metrics for the scrollable. 
[ScrollIntent](https://api.flutter.dev/flutter/widgets/ScrollIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) that represents scrolling the nearest scrollable by an amount appropriate for the [type](https://api.flutter.dev/flutter/widgets/ScrollIntent/type.html) specified. 
[ScrollMetricsNotification](https://api.flutter.dev/flutter/widgets/ScrollMetricsNotification-class.html)
    A notification that a scrollable widget's [ScrollMetrics](https://api.flutter.dev/flutter/widgets/ScrollMetrics-mixin.html) have changed. 
[ScrollNotification](https://api.flutter.dev/flutter/widgets/ScrollNotification-class.html)
    A [Notification](https://api.flutter.dev/flutter/widgets/Notification-class.html) related to scrolling. 
[ScrollNotificationObserver](https://api.flutter.dev/flutter/widgets/ScrollNotificationObserver-class.html)
    Notifies its listeners when a descendant scrolls. 
[ScrollNotificationObserverState](https://api.flutter.dev/flutter/widgets/ScrollNotificationObserverState-class.html)
    The listener list state for a [ScrollNotificationObserver](https://api.flutter.dev/flutter/widgets/ScrollNotificationObserver-class.html) returned by [ScrollNotificationObserver.of](https://api.flutter.dev/flutter/widgets/ScrollNotificationObserver/of.html). 
[ScrollPhysics](https://api.flutter.dev/flutter/widgets/ScrollPhysics-class.html)
    Determines the physics of a [Scrollable](https://api.flutter.dev/flutter/widgets/Scrollable-class.html) widget. 
[ScrollPosition](https://api.flutter.dev/flutter/widgets/ScrollPosition-class.html)
    Determines which portion of the content is visible in a scroll view. 
[ScrollPositionWithSingleContext](https://api.flutter.dev/flutter/widgets/ScrollPositionWithSingleContext-class.html)
    A scroll position that manages scroll activities for a single [ScrollContext](https://api.flutter.dev/flutter/widgets/ScrollContext-class.html). 
[ScrollSpringSimulation](https://api.flutter.dev/flutter/physics/ScrollSpringSimulation-class.html)
    A [SpringSimulation](https://api.flutter.dev/flutter/physics/SpringSimulation-class.html) where the value of [x](https://api.flutter.dev/flutter/physics/ScrollSpringSimulation/x.html) is guaranteed to have exactly the end value when the simulation [isDone](https://api.flutter.dev/flutter/physics/SpringSimulation/isDone.html). 
[ScrollStartNotification](https://api.flutter.dev/flutter/widgets/ScrollStartNotification-class.html)
    A notification that a [Scrollable](https://api.flutter.dev/flutter/widgets/Scrollable-class.html) widget has started scrolling. 
[ScrollToDocumentBoundaryIntent](https://api.flutter.dev/flutter/widgets/ScrollToDocumentBoundaryIntent-class.html)
    Scrolls to the beginning or end of the document depending on the [forward](https://api.flutter.dev/flutter/widgets/DirectionalTextEditingIntent/forward.html) parameter. 
[ScrollUpdateNotification](https://api.flutter.dev/flutter/widgets/ScrollUpdateNotification-class.html)
    A notification that a [Scrollable](https://api.flutter.dev/flutter/widgets/Scrollable-class.html) widget has changed its scroll position. 
[ScrollView](https://api.flutter.dev/flutter/widgets/ScrollView-class.html)
    A widget that scrolls. 
[SelectableRegion](https://api.flutter.dev/flutter/widgets/SelectableRegion-class.html)
    A widget that introduces an area for user selections. 
[SelectableRegionState](https://api.flutter.dev/flutter/widgets/SelectableRegionState-class.html)
    State for a [SelectableRegion](https://api.flutter.dev/flutter/widgets/SelectableRegion-class.html). 
[SelectAction](https://api.flutter.dev/flutter/widgets/SelectAction-class.html)
    An action that selects the currently focused control. 
[SelectAllTextIntent](https://api.flutter.dev/flutter/widgets/SelectAllTextIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) to select everything in the field. 
[SelectIntent](https://api.flutter.dev/flutter/widgets/SelectIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) that selects the currently focused control. 
[SelectionContainer](https://api.flutter.dev/flutter/widgets/SelectionContainer-class.html)
    A container that handles [SelectionEvent](https://api.flutter.dev/flutter/rendering/SelectionEvent-class.html)s for the [Selectable](https://api.flutter.dev/flutter/rendering/Selectable-mixin.html)s in the subtree. 
[SelectionContainerDelegate](https://api.flutter.dev/flutter/widgets/SelectionContainerDelegate-class.html)
    A delegate to handle [SelectionEvent](https://api.flutter.dev/flutter/rendering/SelectionEvent-class.html)s for a [SelectionContainer](https://api.flutter.dev/flutter/widgets/SelectionContainer-class.html). 
[SelectionOverlay](https://api.flutter.dev/flutter/widgets/SelectionOverlay-class.html)
    An object that manages a pair of selection handles and a toolbar. 
[SelectionRegistrarScope](https://api.flutter.dev/flutter/widgets/SelectionRegistrarScope-class.html)
    An inherited widget to host a [SelectionRegistrar](https://api.flutter.dev/flutter/rendering/SelectionRegistrar-class.html) for the subtree. 
[Semantics](https://api.flutter.dev/flutter/widgets/Semantics-class.html)
    A widget that annotates the widget tree with a description of the meaning of the widgets. 
[SemanticsDebugger](https://api.flutter.dev/flutter/widgets/SemanticsDebugger-class.html)
    A widget that visualizes the semantics for the child. 
[SemanticsGestureDelegate](https://api.flutter.dev/flutter/widgets/SemanticsGestureDelegate-class.html)
    A base class that describes what semantics notations a [RawGestureDetector](https://api.flutter.dev/flutter/widgets/RawGestureDetector-class.html) should add to the render object [RenderSemanticsGestureHandler](https://api.flutter.dev/flutter/rendering/RenderSemanticsGestureHandler-class.html). 
[Shader](https://api.flutter.dev/flutter/dart-ui/Shader-class.html)
    Base class for objects such as [Gradient](https://api.flutter.dev/flutter/dart-ui/Gradient-class.html) and [ImageShader](https://api.flutter.dev/flutter/dart-ui/ImageShader-class.html) which correspond to shaders as used by [Paint.shader](https://api.flutter.dev/flutter/dart-ui/Paint/shader.html). 
[ShaderMask](https://api.flutter.dev/flutter/widgets/ShaderMask-class.html)
    A widget that applies a mask generated by a [Shader](https://api.flutter.dev/flutter/dart-ui/Shader-class.html) to its child. 
[ShaderWarmUp](https://api.flutter.dev/flutter/painting/ShaderWarmUp-class.html)
    Interface for drawing an image to warm up Skia shader compilations. 
[Shadow](https://api.flutter.dev/flutter/dart-ui/Shadow-class.html)
    A single shadow. 
[ShapeBorder](https://api.flutter.dev/flutter/painting/ShapeBorder-class.html)
    Base class for shape outlines. 
[ShapeBorderClipper](https://api.flutter.dev/flutter/rendering/ShapeBorderClipper-class.html)
    A [CustomClipper](https://api.flutter.dev/flutter/rendering/CustomClipper-class.html) that clips to the outer path of a [ShapeBorder](https://api.flutter.dev/flutter/painting/ShapeBorder-class.html). 
[ShapeDecoration](https://api.flutter.dev/flutter/painting/ShapeDecoration-class.html)
    An immutable description of how to paint an arbitrary shape. 
[SharedAppData](https://api.flutter.dev/flutter/widgets/SharedAppData-class.html)
    Enables sharing key/value data with its child and all of the child's descendants. 
[ShortcutActivator](https://api.flutter.dev/flutter/widgets/ShortcutActivator-class.html)
    An interface to define the keyboard key combination to trigger a shortcut. 
[ShortcutManager](https://api.flutter.dev/flutter/widgets/ShortcutManager-class.html)
    A manager of keyboard shortcut bindings used by [Shortcuts](https://api.flutter.dev/flutter/widgets/Shortcuts-class.html) to handle key events. 
[ShortcutMapProperty](https://api.flutter.dev/flutter/widgets/ShortcutMapProperty-class.html)
    A [DiagnosticsProperty](https://api.flutter.dev/flutter/foundation/DiagnosticsProperty-class.html) which handles formatting a Map<LogicalKeySet, Intent> (the same type as the [Shortcuts.shortcuts](https://api.flutter.dev/flutter/widgets/Shortcuts/shortcuts.html) property) so that its diagnostic output is human-readable. 
[ShortcutRegistrar](https://api.flutter.dev/flutter/widgets/ShortcutRegistrar-class.html)
    A widget that holds a [ShortcutRegistry](https://api.flutter.dev/flutter/widgets/ShortcutRegistry-class.html) which allows descendants to add, remove, or replace shortcuts. 
[ShortcutRegistry](https://api.flutter.dev/flutter/widgets/ShortcutRegistry-class.html)
    A class used by [ShortcutRegistrar](https://api.flutter.dev/flutter/widgets/ShortcutRegistrar-class.html) that allows adding or removing shortcut bindings by descendants of the [ShortcutRegistrar](https://api.flutter.dev/flutter/widgets/ShortcutRegistrar-class.html). 
[ShortcutRegistryEntry](https://api.flutter.dev/flutter/widgets/ShortcutRegistryEntry-class.html)
    A entry returned by [ShortcutRegistry.addAll](https://api.flutter.dev/flutter/widgets/ShortcutRegistry/addAll.html) that allows the caller to identify the shortcuts they registered with the [ShortcutRegistry](https://api.flutter.dev/flutter/widgets/ShortcutRegistry-class.html) through the [ShortcutRegistrar](https://api.flutter.dev/flutter/widgets/ShortcutRegistrar-class.html). 
[Shortcuts](https://api.flutter.dev/flutter/widgets/Shortcuts-class.html)
    A widget that creates key bindings to specific actions for its descendants. 
[ShortcutSerialization](https://api.flutter.dev/flutter/widgets/ShortcutSerialization-class.html)
    A class used by [MenuSerializableShortcut](https://api.flutter.dev/flutter/widgets/MenuSerializableShortcut-mixin.html) to describe the shortcut for serialization to send to the platform for rendering a [PlatformMenuBar](https://api.flutter.dev/flutter/widgets/PlatformMenuBar-class.html). 
[ShrinkWrappingViewport](https://api.flutter.dev/flutter/widgets/ShrinkWrappingViewport-class.html)
    A widget that is bigger on the inside and shrink wraps its children in the main axis. 
[Simulation](https://api.flutter.dev/flutter/physics/Simulation-class.html)
    The base class for all simulations. 
[SingleActivator](https://api.flutter.dev/flutter/widgets/SingleActivator-class.html)
    A shortcut key combination of a single key and modifiers. 
[SingleChildLayoutDelegate](https://api.flutter.dev/flutter/rendering/SingleChildLayoutDelegate-class.html)
    A delegate for computing the layout of a render object with a single child. 
[SingleChildRenderObjectElement](https://api.flutter.dev/flutter/widgets/SingleChildRenderObjectElement-class.html)
    An [Element](https://api.flutter.dev/flutter/widgets/Element-class.html) that uses a [SingleChildRenderObjectWidget](https://api.flutter.dev/flutter/widgets/SingleChildRenderObjectWidget-class.html) as its configuration. 
[SingleChildRenderObjectWidget](https://api.flutter.dev/flutter/widgets/SingleChildRenderObjectWidget-class.html)
    A superclass for [RenderObjectWidget](https://api.flutter.dev/flutter/widgets/RenderObjectWidget-class.html)s that configure [RenderObject](https://api.flutter.dev/flutter/rendering/RenderObject-class.html) subclasses that have a single child slot. (This superclass only provides the storage for that child, it doesn't actually provide the updating logic.) 
[SingleChildScrollView](https://api.flutter.dev/flutter/widgets/SingleChildScrollView-class.html)
    A box in which a single widget can be scrolled. 
[Size](https://api.flutter.dev/flutter/dart-ui/Size-class.html)
    Holds a 2D floating-point size. 
[SizeChangedLayoutNotification](https://api.flutter.dev/flutter/widgets/SizeChangedLayoutNotification-class.html)
    Indicates that the size of one of the descendants of the object receiving this notification has changed, and that therefore any assumptions about that layout are no longer valid. 
[SizeChangedLayoutNotifier](https://api.flutter.dev/flutter/widgets/SizeChangedLayoutNotifier-class.html)
    A widget that automatically dispatches a [SizeChangedLayoutNotification](https://api.flutter.dev/flutter/widgets/SizeChangedLayoutNotification-class.html) when the layout dimensions of its child change. 
[SizedBox](https://api.flutter.dev/flutter/widgets/SizedBox-class.html)
    A box with a specified size. 
[SizedOverflowBox](https://api.flutter.dev/flutter/widgets/SizedOverflowBox-class.html)
    A widget that is a specific size but passes its original constraints through to its child, which may then overflow. 
[SizeTransition](https://api.flutter.dev/flutter/widgets/SizeTransition-class.html)
    Animates its own size and clips and aligns its child. 
[SizeTween](https://api.flutter.dev/flutter/animation/SizeTween-class.html)
    An interpolation between two sizes. 
[SlideTransition](https://api.flutter.dev/flutter/widgets/SlideTransition-class.html)
    Animates the position of a widget relative to its normal position. 
[SliverAnimatedGrid](https://api.flutter.dev/flutter/widgets/SliverAnimatedGrid-class.html)
    A [SliverGrid](https://api.flutter.dev/flutter/widgets/SliverGrid-class.html) that animates items when they are inserted or removed. 
[SliverAnimatedGridState](https://api.flutter.dev/flutter/widgets/SliverAnimatedGridState-class.html)
    The state for a [SliverAnimatedGrid](https://api.flutter.dev/flutter/widgets/SliverAnimatedGrid-class.html) that animates items when they are inserted or removed. 
[SliverAnimatedList](https://api.flutter.dev/flutter/widgets/SliverAnimatedList-class.html)
    A [SliverList](https://api.flutter.dev/flutter/widgets/SliverList-class.html) that animates items when they are inserted or removed. 
[SliverAnimatedListState](https://api.flutter.dev/flutter/widgets/SliverAnimatedListState-class.html)
    The state for a [SliverAnimatedList](https://api.flutter.dev/flutter/widgets/SliverAnimatedList-class.html) that animates items when they are inserted or removed. 
[SliverAnimatedOpacity](https://api.flutter.dev/flutter/widgets/SliverAnimatedOpacity-class.html)
    Animated version of [SliverOpacity](https://api.flutter.dev/flutter/widgets/SliverOpacity-class.html) which automatically transitions the sliver child's opacity over a given duration whenever the given opacity changes. 
[SliverChildBuilderDelegate](https://api.flutter.dev/flutter/widgets/SliverChildBuilderDelegate-class.html)
    A delegate that supplies children for slivers using a builder callback. 
[SliverChildDelegate](https://api.flutter.dev/flutter/widgets/SliverChildDelegate-class.html)
    A delegate that supplies children for slivers. 
[SliverChildListDelegate](https://api.flutter.dev/flutter/widgets/SliverChildListDelegate-class.html)
    A delegate that supplies children for slivers using an explicit list. 
[SliverFadeTransition](https://api.flutter.dev/flutter/widgets/SliverFadeTransition-class.html)
    Animates the opacity of a sliver widget. 
[SliverFillRemaining](https://api.flutter.dev/flutter/widgets/SliverFillRemaining-class.html)
    A sliver that contains a single box child that fills the remaining space in the viewport. 
[SliverFillViewport](https://api.flutter.dev/flutter/widgets/SliverFillViewport-class.html)
    A sliver that contains multiple box children that each fills the viewport. 
[SliverFixedExtentList](https://api.flutter.dev/flutter/widgets/SliverFixedExtentList-class.html)
    A sliver that places multiple box children with the same main axis extent in a linear array. 
[SliverGrid](https://api.flutter.dev/flutter/widgets/SliverGrid-class.html)
    A sliver that places multiple box children in a two dimensional arrangement. 
[SliverGridDelegate](https://api.flutter.dev/flutter/rendering/SliverGridDelegate-class.html)
    Controls the layout of tiles in a grid. 
[SliverGridDelegateWithFixedCrossAxisCount](https://api.flutter.dev/flutter/rendering/SliverGridDelegateWithFixedCrossAxisCount-class.html)
    Creates grid layouts with a fixed number of tiles in the cross axis. 
[SliverGridDelegateWithMaxCrossAxisExtent](https://api.flutter.dev/flutter/rendering/SliverGridDelegateWithMaxCrossAxisExtent-class.html)
    Creates grid layouts with tiles that each have a maximum cross-axis extent. 
[SliverIgnorePointer](https://api.flutter.dev/flutter/widgets/SliverIgnorePointer-class.html)
    A sliver widget that is invisible during hit testing. 
[SliverLayoutBuilder](https://api.flutter.dev/flutter/widgets/SliverLayoutBuilder-class.html)
    Builds a sliver widget tree that can depend on its own [SliverConstraints](https://api.flutter.dev/flutter/rendering/SliverConstraints-class.html). 
[SliverList](https://api.flutter.dev/flutter/widgets/SliverList-class.html)
    A sliver that places multiple box children in a linear array along the main axis. 
[SliverMultiBoxAdaptorElement](https://api.flutter.dev/flutter/widgets/SliverMultiBoxAdaptorElement-class.html)
    An element that lazily builds children for a [SliverMultiBoxAdaptorWidget](https://api.flutter.dev/flutter/widgets/SliverMultiBoxAdaptorWidget-class.html). 
[SliverMultiBoxAdaptorWidget](https://api.flutter.dev/flutter/widgets/SliverMultiBoxAdaptorWidget-class.html)
    A base class for slivers that have multiple box children. 
[SliverOffstage](https://api.flutter.dev/flutter/widgets/SliverOffstage-class.html)
    A sliver that lays its sliver child out as if it was in the tree, but without painting anything, without making the sliver child available for hit testing, and without taking any room in the parent. 
[SliverOpacity](https://api.flutter.dev/flutter/widgets/SliverOpacity-class.html)
    A sliver widget that makes its sliver child partially transparent. 
[SliverOverlapAbsorber](https://api.flutter.dev/flutter/widgets/SliverOverlapAbsorber-class.html)
    A sliver that wraps another, forcing its layout extent to be treated as overlap. 
[SliverOverlapAbsorberHandle](https://api.flutter.dev/flutter/widgets/SliverOverlapAbsorberHandle-class.html)
    Handle to provide to a [SliverOverlapAbsorber](https://api.flutter.dev/flutter/widgets/SliverOverlapAbsorber-class.html), a [SliverOverlapInjector](https://api.flutter.dev/flutter/widgets/SliverOverlapInjector-class.html), and an [NestedScrollViewViewport](https://api.flutter.dev/flutter/widgets/NestedScrollViewViewport-class.html), to shift overlap in a [NestedScrollView](https://api.flutter.dev/flutter/widgets/NestedScrollView-class.html). 
[SliverOverlapInjector](https://api.flutter.dev/flutter/widgets/SliverOverlapInjector-class.html)
    A sliver that has a sliver geometry based on the values stored in a [SliverOverlapAbsorberHandle](https://api.flutter.dev/flutter/widgets/SliverOverlapAbsorberHandle-class.html). 
[SliverPadding](https://api.flutter.dev/flutter/widgets/SliverPadding-class.html)
    A sliver that applies padding on each side of another sliver. 
[SliverPersistentHeader](https://api.flutter.dev/flutter/widgets/SliverPersistentHeader-class.html)
    A sliver whose size varies when the sliver is scrolled to the edge of the viewport opposite the sliver's [GrowthDirection](https://api.flutter.dev/flutter/rendering/GrowthDirection.html). 
[SliverPersistentHeaderDelegate](https://api.flutter.dev/flutter/widgets/SliverPersistentHeaderDelegate-class.html)
    Delegate for configuring a [SliverPersistentHeader](https://api.flutter.dev/flutter/widgets/SliverPersistentHeader-class.html). 
[SliverPrototypeExtentList](https://api.flutter.dev/flutter/widgets/SliverPrototypeExtentList-class.html)
    A sliver that places its box children in a linear array and constrains them to have the same extent as a prototype item along the main axis. 
[SliverReorderableList](https://api.flutter.dev/flutter/widgets/SliverReorderableList-class.html)
    A sliver list that allows the user to interactively reorder the list items. 
[SliverReorderableListState](https://api.flutter.dev/flutter/widgets/SliverReorderableListState-class.html)
    The state for a sliver list that allows the user to interactively reorder the list items. 
[SliverSafeArea](https://api.flutter.dev/flutter/widgets/SliverSafeArea-class.html)
    A sliver that insets another sliver by sufficient padding to avoid intrusions by the operating system. 
[SliverToBoxAdapter](https://api.flutter.dev/flutter/widgets/SliverToBoxAdapter-class.html)
    A sliver that contains a single box widget. 
[SliverVisibility](https://api.flutter.dev/flutter/widgets/SliverVisibility-class.html)
    Whether to show or hide a sliver child. 
[SliverWithKeepAliveWidget](https://api.flutter.dev/flutter/widgets/SliverWithKeepAliveWidget-class.html)
    A base class for slivers that have [KeepAlive](https://api.flutter.dev/flutter/widgets/KeepAlive-class.html) children. 
[SlottedRenderObjectElement](https://api.flutter.dev/flutter/widgets/SlottedRenderObjectElement-class.html)<S>
    Element used by the [SlottedMultiChildRenderObjectWidgetMixin](https://api.flutter.dev/flutter/widgets/SlottedMultiChildRenderObjectWidgetMixin-mixin.html). 
[SnapshotController](https://api.flutter.dev/flutter/widgets/SnapshotController-class.html)
    A controller for the [SnapshotWidget](https://api.flutter.dev/flutter/widgets/SnapshotWidget-class.html) that controls when the child image is displayed and when to regenerated the child image. 
[SnapshotPainter](https://api.flutter.dev/flutter/widgets/SnapshotPainter-class.html)
    A painter used to paint either a snapshot or the child widgets that would be a snapshot. 
[SnapshotWidget](https://api.flutter.dev/flutter/widgets/SnapshotWidget-class.html)
    A widget that can replace its child with a snapshotted version of the child. 
[Spacer](https://api.flutter.dev/flutter/widgets/Spacer-class.html)
    Spacer creates an adjustable, empty spacer that can be used to tune the spacing between widgets in a [Flex](https://api.flutter.dev/flutter/widgets/Flex-class.html) container, like [Row](https://api.flutter.dev/flutter/widgets/Row-class.html) or [Column](https://api.flutter.dev/flutter/widgets/Column-class.html). 
[SpellCheckConfiguration](https://api.flutter.dev/flutter/widgets/SpellCheckConfiguration-class.html)
    Controls how spell check is performed for text input. 
[SpringDescription](https://api.flutter.dev/flutter/physics/SpringDescription-class.html)
    Structure that describes a spring's constants. 
[Stack](https://api.flutter.dev/flutter/widgets/Stack-class.html)
    A widget that positions its children relative to the edges of its box. 
[StadiumBorder](https://api.flutter.dev/flutter/painting/StadiumBorder-class.html)
    A border that fits a stadium-shaped border (a box with semicircles on the ends) within the rectangle of the widget it is applied to. 
[StarBorder](https://api.flutter.dev/flutter/painting/StarBorder-class.html)
    A border that fits a star or polygon-shaped border within the rectangle of the widget it is applied to. 
[State](https://api.flutter.dev/flutter/widgets/State-class.html)<T extends [StatefulWidget](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html)>
    The logic and internal state for a [StatefulWidget](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html). 
[StatefulBuilder](https://api.flutter.dev/flutter/widgets/StatefulBuilder-class.html)
    A platonic widget that both has state and calls a closure to obtain its child widget. 
[StatefulElement](https://api.flutter.dev/flutter/widgets/StatefulElement-class.html)
    An [Element](https://api.flutter.dev/flutter/widgets/Element-class.html) that uses a [StatefulWidget](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html) as its configuration. 
[StatefulWidget](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html)
    A widget that has mutable state. 
[StatelessElement](https://api.flutter.dev/flutter/widgets/StatelessElement-class.html)
    An [Element](https://api.flutter.dev/flutter/widgets/Element-class.html) that uses a [StatelessWidget](https://api.flutter.dev/flutter/widgets/StatelessWidget-class.html) as its configuration. 
[StatelessWidget](https://api.flutter.dev/flutter/widgets/StatelessWidget-class.html)
    A widget that does not require mutable state. 
[StatusTransitionWidget](https://api.flutter.dev/flutter/widgets/StatusTransitionWidget-class.html)
    A widget that rebuilds when the given animation changes status. 
[StepTween](https://api.flutter.dev/flutter/animation/StepTween-class.html)
    An interpolation between two integers that floors. 
[StreamBuilder](https://api.flutter.dev/flutter/widgets/StreamBuilder-class.html)<T>
    Widget that builds itself based on the latest snapshot of interaction with a [Stream](https://api.flutter.dev/flutter/dart-async/Stream-class.html). 
[StreamBuilderBase](https://api.flutter.dev/flutter/widgets/StreamBuilderBase-class.html)<T, S>
    Base class for widgets that build themselves based on interaction with a specified [Stream](https://api.flutter.dev/flutter/dart-async/Stream-class.html). 
[StretchingOverscrollIndicator](https://api.flutter.dev/flutter/widgets/StretchingOverscrollIndicator-class.html)
    A Material Design visual indication that a scroll view has overscrolled. 
[StrutStyle](https://api.flutter.dev/flutter/painting/StrutStyle-class.html)
    Defines the strut, which sets the minimum height a line can be relative to the baseline. 
[SweepGradient](https://api.flutter.dev/flutter/painting/SweepGradient-class.html)
    A 2D sweep gradient. 
[SystemMouseCursors](https://api.flutter.dev/flutter/services/SystemMouseCursors-class.html)
    A collection of system [MouseCursor](https://api.flutter.dev/flutter/services/MouseCursor-class.html)s. 
[Table](https://api.flutter.dev/flutter/widgets/Table-class.html)
    A widget that uses the table layout algorithm for its children. 
[TableBorder](https://api.flutter.dev/flutter/rendering/TableBorder-class.html)
    Border specification for [Table](https://api.flutter.dev/flutter/widgets/Table-class.html) widgets. 
[TableCell](https://api.flutter.dev/flutter/widgets/TableCell-class.html)
    A widget that controls how a child of a [Table](https://api.flutter.dev/flutter/widgets/Table-class.html) is aligned. 
[TableColumnWidth](https://api.flutter.dev/flutter/rendering/TableColumnWidth-class.html)
    Base class to describe how wide a column in a [RenderTable](https://api.flutter.dev/flutter/rendering/RenderTable-class.html) should be. 
[TableRow](https://api.flutter.dev/flutter/widgets/TableRow-class.html)
    A horizontal group of cells in a [Table](https://api.flutter.dev/flutter/widgets/Table-class.html). 
[TapAndDragGestureRecognizer](https://api.flutter.dev/flutter/widgets/TapAndDragGestureRecognizer-class.html)
    Recognizes taps along with both horizontal and vertical movement. 
[TapAndHorizontalDragGestureRecognizer](https://api.flutter.dev/flutter/widgets/TapAndHorizontalDragGestureRecognizer-class.html)
    Recognizes taps along with movement in the horizontal direction. 
[TapAndPanGestureRecognizer](https://api.flutter.dev/flutter/widgets/TapAndPanGestureRecognizer-class.html)
    Recognizes taps along with both horizontal and vertical movement. 
[TapDownDetails](https://api.flutter.dev/flutter/gestures/TapDownDetails-class.html)
    Details for [GestureTapDownCallback](https://api.flutter.dev/flutter/gestures/GestureTapDownCallback.html), such as position. 
[TapDragDownDetails](https://api.flutter.dev/flutter/widgets/TapDragDownDetails-class.html)
    Details for [GestureTapDragDownCallback](https://api.flutter.dev/flutter/widgets/GestureTapDragDownCallback.html), such as the number of consecutive taps. 
[TapDragEndDetails](https://api.flutter.dev/flutter/widgets/TapDragEndDetails-class.html)
    Details for [GestureTapDragEndCallback](https://api.flutter.dev/flutter/widgets/GestureTapDragEndCallback.html), such as the number of consecutive taps. 
[TapDragStartDetails](https://api.flutter.dev/flutter/widgets/TapDragStartDetails-class.html)
    Details for [GestureTapDragStartCallback](https://api.flutter.dev/flutter/widgets/GestureTapDragStartCallback.html), such as the number of consecutive taps. 
[TapDragUpdateDetails](https://api.flutter.dev/flutter/widgets/TapDragUpdateDetails-class.html)
    Details for [GestureTapDragUpdateCallback](https://api.flutter.dev/flutter/widgets/GestureTapDragUpdateCallback.html), such as the number of consecutive taps. 
[TapDragUpDetails](https://api.flutter.dev/flutter/widgets/TapDragUpDetails-class.html)
    Details for [GestureTapDragUpCallback](https://api.flutter.dev/flutter/widgets/GestureTapDragUpCallback.html), such as the number of consecutive taps. 
[TapRegion](https://api.flutter.dev/flutter/widgets/TapRegion-class.html)
    A widget that defines a region that can detect taps inside or outside of itself and any group of regions it belongs to, without participating in the [gesture disambiguation](https://flutter.dev/gestures/#gesture-disambiguation) system. 
[TapRegionRegistry](https://api.flutter.dev/flutter/widgets/TapRegionRegistry-class.html)
    An interface for registering and unregistering a [RenderTapRegion](https://api.flutter.dev/flutter/widgets/RenderTapRegion-class.html) (typically created with a [TapRegion](https://api.flutter.dev/flutter/widgets/TapRegion-class.html) widget) with a [RenderTapRegionSurface](https://api.flutter.dev/flutter/widgets/RenderTapRegionSurface-class.html) (typically created with a [TapRegionSurface](https://api.flutter.dev/flutter/widgets/TapRegionSurface-class.html) widget). 
[TapRegionSurface](https://api.flutter.dev/flutter/widgets/TapRegionSurface-class.html)
    A widget that provides notification of a tap inside or outside of a set of registered regions, without participating in the [gesture disambiguation](https://flutter.dev/gestures/#gesture-disambiguation) system. 
[TapUpDetails](https://api.flutter.dev/flutter/gestures/TapUpDetails-class.html)
    Details for [GestureTapUpCallback](https://api.flutter.dev/flutter/gestures/GestureTapUpCallback.html), such as position. 
[Text](https://api.flutter.dev/flutter/widgets/Text-class.html)
    A run of text with a single style. 
[TextAlignVertical](https://api.flutter.dev/flutter/painting/TextAlignVertical-class.html)
    The vertical alignment of text within an input box. 
[TextBox](https://api.flutter.dev/flutter/dart-ui/TextBox-class.html)
    A rectangle enclosing a run of text. 
[TextDecoration](https://api.flutter.dev/flutter/dart-ui/TextDecoration-class.html)
    A linear decoration to draw near the text. 
[TextEditingController](https://api.flutter.dev/flutter/widgets/TextEditingController-class.html)
    A controller for an editable text field. 
[TextEditingValue](https://api.flutter.dev/flutter/services/TextEditingValue-class.html)
    The current text, selection, and composing state for editing a run of text. 
[TextFieldTapRegion](https://api.flutter.dev/flutter/widgets/TextFieldTapRegion-class.html)
    A [TapRegion](https://api.flutter.dev/flutter/widgets/TapRegion-class.html) that adds its children to the tap region group for widgets based on the [EditableText](https://api.flutter.dev/flutter/widgets/EditableText-class.html) text editing widget, such as [TextField](https://api.flutter.dev/flutter/material/TextField-class.html) and [CupertinoTextField](https://api.flutter.dev/flutter/cupertino/CupertinoTextField-class.html). 
[TextHeightBehavior](https://api.flutter.dev/flutter/dart-ui/TextHeightBehavior-class.html)
    Defines how to apply TextStyle.height over and under text. 
[TextInputType](https://api.flutter.dev/flutter/services/TextInputType-class.html)
    The type of information for which to optimize the text input control. 
[TextMagnifierConfiguration](https://api.flutter.dev/flutter/widgets/TextMagnifierConfiguration-class.html)
    A configuration object for a magnifier. 
[TextPainter](https://api.flutter.dev/flutter/painting/TextPainter-class.html)
    An object that paints a [TextSpan](https://api.flutter.dev/flutter/painting/TextSpan-class.html) tree into a [Canvas](https://api.flutter.dev/flutter/dart-ui/Canvas-class.html). 
[TextPosition](https://api.flutter.dev/flutter/dart-ui/TextPosition-class.html)
    A position in a string of text. 
[TextRange](https://api.flutter.dev/flutter/dart-ui/TextRange-class.html)
    A range of characters in a string of text. 
[TextSelection](https://api.flutter.dev/flutter/services/TextSelection-class.html)
    A range of text that represents a selection. 
[TextSelectionControls](https://api.flutter.dev/flutter/widgets/TextSelectionControls-class.html)
    An interface for building the selection UI, to be provided by the implementer of the toolbar widget. 
[TextSelectionGestureDetector](https://api.flutter.dev/flutter/widgets/TextSelectionGestureDetector-class.html)
    A gesture detector to respond to non-exclusive event chains for a text field. 
[TextSelectionGestureDetectorBuilder](https://api.flutter.dev/flutter/widgets/TextSelectionGestureDetectorBuilder-class.html)
    Builds a [TextSelectionGestureDetector](https://api.flutter.dev/flutter/widgets/TextSelectionGestureDetector-class.html) to wrap an [EditableText](https://api.flutter.dev/flutter/widgets/EditableText-class.html). 
[TextSelectionGestureDetectorBuilderDelegate](https://api.flutter.dev/flutter/widgets/TextSelectionGestureDetectorBuilderDelegate-class.html)
    Delegate interface for the [TextSelectionGestureDetectorBuilder](https://api.flutter.dev/flutter/widgets/TextSelectionGestureDetectorBuilder-class.html). 
[TextSelectionOverlay](https://api.flutter.dev/flutter/widgets/TextSelectionOverlay-class.html)
    An object that manages a pair of text selection handles for a [RenderEditable](https://api.flutter.dev/flutter/rendering/RenderEditable-class.html). 
[TextSelectionPoint](https://api.flutter.dev/flutter/rendering/TextSelectionPoint-class.html)
    Represents the coordinates of the point in a selection, and the text direction at that point, relative to top left of the [RenderEditable](https://api.flutter.dev/flutter/rendering/RenderEditable-class.html) that holds the selection. 
[TextSelectionToolbarAnchors](https://api.flutter.dev/flutter/widgets/TextSelectionToolbarAnchors-class.html)
    The position information for a text selection toolbar. 
[TextSelectionToolbarLayoutDelegate](https://api.flutter.dev/flutter/widgets/TextSelectionToolbarLayoutDelegate-class.html)
    Positions the toolbar above [anchorAbove](https://api.flutter.dev/flutter/widgets/TextSelectionToolbarLayoutDelegate/anchorAbove.html) if it fits, or otherwise below [anchorBelow](https://api.flutter.dev/flutter/widgets/TextSelectionToolbarLayoutDelegate/anchorBelow.html). 
[TextSpan](https://api.flutter.dev/flutter/painting/TextSpan-class.html)
    An immutable span of text. 
[TextStyle](https://api.flutter.dev/flutter/painting/TextStyle-class.html)
    An immutable style describing how to format and paint text. 
[TextStyleTween](https://api.flutter.dev/flutter/widgets/TextStyleTween-class.html)
    An interpolation between two [TextStyle](https://api.flutter.dev/flutter/painting/TextStyle-class.html)s. 
[Texture](https://api.flutter.dev/flutter/widgets/Texture-class.html)
    A rectangle upon which a backend texture is mapped. 
[ThreePointCubic](https://api.flutter.dev/flutter/animation/ThreePointCubic-class.html)
    A cubic polynomial composed of two curves that share a common center point. 
[Threshold](https://api.flutter.dev/flutter/animation/Threshold-class.html)
    A curve that is 0.0 until it hits the threshold, then it jumps to 1.0. 
[TickerFuture](https://api.flutter.dev/flutter/scheduler/TickerFuture-class.html)
    An object representing an ongoing [Ticker](https://api.flutter.dev/flutter/scheduler/Ticker-class.html) sequence. 
[TickerMode](https://api.flutter.dev/flutter/widgets/TickerMode-class.html)
    Enables or disables tickers (and thus animation controllers) in the widget subtree. 
[TickerProvider](https://api.flutter.dev/flutter/scheduler/TickerProvider-class.html)
    An interface implemented by classes that can vend [Ticker](https://api.flutter.dev/flutter/scheduler/Ticker-class.html) objects. 
[Title](https://api.flutter.dev/flutter/widgets/Title-class.html)
    A widget that describes this app in the operating system. 
[Tolerance](https://api.flutter.dev/flutter/physics/Tolerance-class.html)
    Structure that specifies maximum allowable magnitudes for distances, durations, and velocity differences to be considered equal. 
[ToolbarItemsParentData](https://api.flutter.dev/flutter/widgets/ToolbarItemsParentData-class.html)
    ParentData that determines whether or not to paint the corresponding child. 
[ToolbarOptions](https://api.flutter.dev/flutter/widgets/ToolbarOptions-class.html)
    Toolbar configuration for [EditableText](https://api.flutter.dev/flutter/widgets/EditableText-class.html). 
[TrackingScrollController](https://api.flutter.dev/flutter/widgets/TrackingScrollController-class.html)
    A [ScrollController](https://api.flutter.dev/flutter/widgets/ScrollController-class.html) whose [initialScrollOffset](https://api.flutter.dev/flutter/widgets/TrackingScrollController/initialScrollOffset.html) tracks its most recently updated [ScrollPosition](https://api.flutter.dev/flutter/widgets/ScrollPosition-class.html). 
[TrainHoppingAnimation](https://api.flutter.dev/flutter/animation/TrainHoppingAnimation-class.html)
    This animation starts by proxying one animation, but when the value of that animation crosses the value of the second (either because the second is going in the opposite direction, or because the one overtakes the other), the animation hops over to proxying the second animation. 
[Transform](https://api.flutter.dev/flutter/widgets/Transform-class.html)
    A widget that applies a transformation before painting its child. 
[TransformationController](https://api.flutter.dev/flutter/widgets/TransformationController-class.html)
    A thin wrapper on [ValueNotifier](https://api.flutter.dev/flutter/foundation/ValueNotifier-class.html) whose value is a [Matrix4](https://api.flutter.dev/flutter/vector_math_64/Matrix4-class.html) representing a transformation. 
[TransformProperty](https://api.flutter.dev/flutter/painting/TransformProperty-class.html)
    Property which handles [Matrix4](https://api.flutter.dev/flutter/vector_math_64/Matrix4-class.html) that represent transforms. 
[TransitionDelegate](https://api.flutter.dev/flutter/widgets/TransitionDelegate-class.html)<T>
    The delegate that decides how pages added and removed from [Navigator.pages](https://api.flutter.dev/flutter/widgets/Navigator/pages.html) transition in or out of the screen. 
[TransitionRoute](https://api.flutter.dev/flutter/widgets/TransitionRoute-class.html)<T>
    A route with entrance and exit transitions. 
[TransposeCharactersIntent](https://api.flutter.dev/flutter/widgets/TransposeCharactersIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) that represents a user interaction that attempts to swap the characters immediately around the cursor. 
[Tween](https://api.flutter.dev/flutter/animation/Tween-class.html)<T extends [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)?>
    A linear interpolation between a beginning and ending value. 
[TweenAnimationBuilder](https://api.flutter.dev/flutter/widgets/TweenAnimationBuilder-class.html)<T extends [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)?>
    [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) builder that animates a property of a [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) to a target value whenever the target value changes. 
[TweenSequence](https://api.flutter.dev/flutter/animation/TweenSequence-class.html)<T>
    Enables creating an [Animation](https://api.flutter.dev/flutter/animation/Animation-class.html) whose value is defined by a sequence of [Tween](https://api.flutter.dev/flutter/animation/Tween-class.html)s. 
[TweenSequenceItem](https://api.flutter.dev/flutter/animation/TweenSequenceItem-class.html)<T>
    A simple holder for one element of a [TweenSequence](https://api.flutter.dev/flutter/animation/TweenSequence-class.html). 
[UiKitView](https://api.flutter.dev/flutter/widgets/UiKitView-class.html)
    Embeds an iOS view in the Widget hierarchy. 
[UnconstrainedBox](https://api.flutter.dev/flutter/widgets/UnconstrainedBox-class.html)
    A widget that imposes no constraints on its child, allowing it to render at its "natural" size. 
[UndoHistory](https://api.flutter.dev/flutter/widgets/UndoHistory-class.html)<T>
    Provides undo/redo capabilities for a [ValueNotifier](https://api.flutter.dev/flutter/foundation/ValueNotifier-class.html). 
[UndoHistoryController](https://api.flutter.dev/flutter/widgets/UndoHistoryController-class.html)
    A controller for the undo history, for example for an editable text field. 
[UndoHistoryState](https://api.flutter.dev/flutter/widgets/UndoHistoryState-class.html)<T>
    State for a [UndoHistory](https://api.flutter.dev/flutter/widgets/UndoHistory-class.html). 
[UndoHistoryValue](https://api.flutter.dev/flutter/widgets/UndoHistoryValue-class.html)
    Represents whether the current undo stack can undo or redo. 
[UndoTextIntent](https://api.flutter.dev/flutter/widgets/UndoTextIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) that represents a user interaction that attempts to go back to the previous editing state. 
[UniqueKey](https://api.flutter.dev/flutter/foundation/UniqueKey-class.html)
    A key that is only equal to itself. 
[UniqueWidget](https://api.flutter.dev/flutter/widgets/UniqueWidget-class.html)<T extends [State](https://api.flutter.dev/flutter/widgets/State-class.html)<[StatefulWidget](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html)>>
    Base class for stateful widgets that have exactly one inflated instance in the tree. 
[UnmanagedRestorationScope](https://api.flutter.dev/flutter/widgets/UnmanagedRestorationScope-class.html)
    Inserts a provided [RestorationBucket](https://api.flutter.dev/flutter/services/RestorationBucket-class.html) into the widget tree and makes it available to descendants via [RestorationScope.of](https://api.flutter.dev/flutter/widgets/RestorationScope/of.html). 
[UpdateSelectionIntent](https://api.flutter.dev/flutter/widgets/UpdateSelectionIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) that represents a user interaction that attempts to change the selection in an input field. 
[UserScrollNotification](https://api.flutter.dev/flutter/widgets/UserScrollNotification-class.html)
    A notification that the user has changed the [ScrollDirection](https://api.flutter.dev/flutter/rendering/ScrollDirection.html) in which they are scrolling, or have stopped scrolling. 
[ValueKey](https://api.flutter.dev/flutter/foundation/ValueKey-class.html)<T>
    A key that uses a value of a particular type to identify itself. 
[ValueListenableBuilder](https://api.flutter.dev/flutter/widgets/ValueListenableBuilder-class.html)<T>
    A widget whose content stays synced with a [ValueListenable](https://api.flutter.dev/flutter/foundation/ValueListenable-class.html). 
[ValueNotifier](https://api.flutter.dev/flutter/foundation/ValueNotifier-class.html)<T>
    A [ChangeNotifier](https://api.flutter.dev/flutter/foundation/ChangeNotifier-class.html) that holds a single value. 
[Velocity](https://api.flutter.dev/flutter/gestures/Velocity-class.html)
    A velocity in two dimensions. 
[View](https://api.flutter.dev/flutter/widgets/View-class.html)
    Injects a [FlutterView](https://api.flutter.dev/flutter/dart-ui/FlutterView-class.html) into the tree and makes it available to descendants within the same [LookupBoundary](https://api.flutter.dev/flutter/widgets/LookupBoundary-class.html) via [View.of](https://api.flutter.dev/flutter/widgets/View/of.html) and [View.maybeOf](https://api.flutter.dev/flutter/widgets/View/maybeOf.html). 
[Viewport](https://api.flutter.dev/flutter/widgets/Viewport-class.html)
    A widget that is bigger on the inside. 
[Visibility](https://api.flutter.dev/flutter/widgets/Visibility-class.html)
    Whether to show or hide a child. 
[VoidCallbackAction](https://api.flutter.dev/flutter/widgets/VoidCallbackAction-class.html)
    An [Action](https://api.flutter.dev/flutter/widgets/Action-class.html) that invokes the [VoidCallback](https://api.flutter.dev/flutter/dart-ui/VoidCallback.html) given to it in the [VoidCallbackIntent](https://api.flutter.dev/flutter/widgets/VoidCallbackIntent-class.html) passed to it when invoked. 
[VoidCallbackIntent](https://api.flutter.dev/flutter/widgets/VoidCallbackIntent-class.html)
    An [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html) that keeps a [VoidCallback](https://api.flutter.dev/flutter/dart-ui/VoidCallback.html) to be invoked by a [VoidCallbackAction](https://api.flutter.dev/flutter/widgets/VoidCallbackAction-class.html) when it receives this intent. 
[Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html)
    Describes the configuration for an [Element](https://api.flutter.dev/flutter/widgets/Element-class.html). 
[WidgetInspector](https://api.flutter.dev/flutter/widgets/WidgetInspector-class.html)
    A widget that enables inspecting the child widget's structure. 
[WidgetOrderTraversalPolicy](https://api.flutter.dev/flutter/widgets/WidgetOrderTraversalPolicy-class.html)
    A [FocusTraversalPolicy](https://api.flutter.dev/flutter/widgets/FocusTraversalPolicy-class.html) that traverses the focus order in widget hierarchy order. 
[WidgetsApp](https://api.flutter.dev/flutter/widgets/WidgetsApp-class.html)
    A convenience widget that wraps a number of widgets that are commonly required for an application. 
[WidgetsBindingObserver](https://api.flutter.dev/flutter/widgets/WidgetsBindingObserver-class.html)
    Interface for classes that register with the Widgets layer binding. 
[WidgetsFlutterBinding](https://api.flutter.dev/flutter/widgets/WidgetsFlutterBinding-class.html)
    A concrete binding for applications based on the Widgets framework. 
[WidgetsLocalizations](https://api.flutter.dev/flutter/widgets/WidgetsLocalizations-class.html)
    Interface for localized resource values for the lowest levels of the Flutter framework. 
[WidgetSpan](https://api.flutter.dev/flutter/widgets/WidgetSpan-class.html)
    An immutable widget that is embedded inline within text. 
[WidgetToRenderBoxAdapter](https://api.flutter.dev/flutter/widgets/WidgetToRenderBoxAdapter-class.html)
    An adapter for placing a specific [RenderBox](https://api.flutter.dev/flutter/rendering/RenderBox-class.html) in the widget tree. 
[WillPopScope](https://api.flutter.dev/flutter/widgets/WillPopScope-class.html)
    Registers a callback to veto attempts by the user to dismiss the enclosing [ModalRoute](https://api.flutter.dev/flutter/widgets/ModalRoute-class.html). 
[WordBoundary](https://api.flutter.dev/flutter/painting/WordBoundary-class.html)
    A [TextBoundary](https://api.flutter.dev/flutter/services/TextBoundary-class.html) subclass for locating word breaks. 
[Wrap](https://api.flutter.dev/flutter/widgets/Wrap-class.html)
    A widget that displays its children in multiple horizontal or vertical runs. 

Mixins

[AnimationEagerListenerMixin](https://api.flutter.dev/flutter/animation/AnimationEagerListenerMixin-mixin.html)
    A mixin that replaces the [didRegisterListener](https://api.flutter.dev/flutter/animation/AnimationEagerListenerMixin/didRegisterListener.html)/[didUnregisterListener](https://api.flutter.dev/flutter/animation/AnimationEagerListenerMixin/didUnregisterListener.html) contract with a dispose contract. 
[AnimationLazyListenerMixin](https://api.flutter.dev/flutter/animation/AnimationLazyListenerMixin-mixin.html)
    A mixin that helps listen to another object only when this object has registered listeners. 
[AnimationLocalListenersMixin](https://api.flutter.dev/flutter/animation/AnimationLocalListenersMixin-mixin.html)
    A mixin that implements the [addListener](https://api.flutter.dev/flutter/animation/AnimationLocalListenersMixin/addListener.html)/[removeListener](https://api.flutter.dev/flutter/animation/AnimationLocalListenersMixin/removeListener.html) protocol and notifies all the registered listeners when [notifyListeners](https://api.flutter.dev/flutter/animation/AnimationLocalListenersMixin/notifyListeners.html) is called. 
[AnimationLocalStatusListenersMixin](https://api.flutter.dev/flutter/animation/AnimationLocalStatusListenersMixin-mixin.html)
    A mixin that implements the addStatusListener/removeStatusListener protocol and notifies all the registered listeners when notifyStatusListeners is called. 
[AnimationWithParentMixin](https://api.flutter.dev/flutter/animation/AnimationWithParentMixin-mixin.html)<T>
    Implements most of the [Animation](https://api.flutter.dev/flutter/animation/Animation-class.html) interface by deferring its behavior to a given [parent](https://api.flutter.dev/flutter/animation/AnimationWithParentMixin/parent.html) Animation. 
[AutomaticKeepAliveClientMixin](https://api.flutter.dev/flutter/widgets/AutomaticKeepAliveClientMixin-mixin.html)<T extends [StatefulWidget](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html)>
    A mixin with convenience methods for clients of [AutomaticKeepAlive](https://api.flutter.dev/flutter/widgets/AutomaticKeepAlive-class.html). Used with [State](https://api.flutter.dev/flutter/widgets/State-class.html) subclasses. 
[DirectionalFocusTraversalPolicyMixin](https://api.flutter.dev/flutter/widgets/DirectionalFocusTraversalPolicyMixin-mixin.html)
    A mixin class that provides an implementation for finding a node in a particular direction. 
[LocalHistoryRoute](https://api.flutter.dev/flutter/widgets/LocalHistoryRoute-mixin.html)<T>
    A mixin used by routes to handle back navigations internally by popping a list. 
[MenuSerializableShortcut](https://api.flutter.dev/flutter/widgets/MenuSerializableShortcut-mixin.html)
    A mixin allowing a [ShortcutActivator](https://api.flutter.dev/flutter/widgets/ShortcutActivator-class.html) to provide data for serialization of the shortcut when sending to the platform. 
[NotifiableElementMixin](https://api.flutter.dev/flutter/widgets/NotifiableElementMixin-mixin.html)
    Mixin this class to allow receiving [Notification](https://api.flutter.dev/flutter/widgets/Notification-class.html) objects dispatched by child elements. 
[PaintingBinding](https://api.flutter.dev/flutter/painting/PaintingBinding-mixin.html)
    Binding for the painting library. 
[PopNavigatorRouterDelegateMixin](https://api.flutter.dev/flutter/widgets/PopNavigatorRouterDelegateMixin-mixin.html)<T>
    A mixin that wires [RouterDelegate.popRoute](https://api.flutter.dev/flutter/widgets/RouterDelegate/popRoute.html) to the [Navigator](https://api.flutter.dev/flutter/widgets/Navigator-class.html) it builds. 
[RenderConstrainedLayoutBuilder](https://api.flutter.dev/flutter/widgets/RenderConstrainedLayoutBuilder-mixin.html)<ConstraintType extends [Constraints](https://api.flutter.dev/flutter/rendering/Constraints-class.html), ChildType extends [RenderObject](https://api.flutter.dev/flutter/rendering/RenderObject-class.html)>
    Generic mixin for [RenderObject](https://api.flutter.dev/flutter/rendering/RenderObject-class.html)s created by [ConstrainedLayoutBuilder](https://api.flutter.dev/flutter/widgets/ConstrainedLayoutBuilder-class.html). 
[RestorationMixin](https://api.flutter.dev/flutter/widgets/RestorationMixin-mixin.html)<S extends [StatefulWidget](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html)>
    Manages the restoration data for a [State](https://api.flutter.dev/flutter/widgets/State-class.html) object of a [StatefulWidget](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html). 
[RootElementMixin](https://api.flutter.dev/flutter/widgets/RootElementMixin-mixin.html)
    Mixin for the element at the root of the tree. 
[ScrollMetrics](https://api.flutter.dev/flutter/widgets/ScrollMetrics-mixin.html)
    A description of a [Scrollable](https://api.flutter.dev/flutter/widgets/Scrollable-class.html)'s contents, useful for modeling the state of its viewport. 
[SingleTickerProviderStateMixin](https://api.flutter.dev/flutter/widgets/SingleTickerProviderStateMixin-mixin.html)<T extends [StatefulWidget](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html)>
    Provides a single [Ticker](https://api.flutter.dev/flutter/scheduler/Ticker-class.html) that is configured to only tick while the current tree is enabled, as defined by [TickerMode](https://api.flutter.dev/flutter/widgets/TickerMode-class.html). 
[SlottedContainerRenderObjectMixin](https://api.flutter.dev/flutter/widgets/SlottedContainerRenderObjectMixin-mixin.html)<S>
    Mixin for a [RenderBox](https://api.flutter.dev/flutter/rendering/RenderBox-class.html) configured by a [SlottedMultiChildRenderObjectWidgetMixin](https://api.flutter.dev/flutter/widgets/SlottedMultiChildRenderObjectWidgetMixin-mixin.html). 
[SlottedMultiChildRenderObjectWidgetMixin](https://api.flutter.dev/flutter/widgets/SlottedMultiChildRenderObjectWidgetMixin-mixin.html)<S>
    A mixin for a [RenderObjectWidget](https://api.flutter.dev/flutter/widgets/RenderObjectWidget-class.html) that configures a [RenderObject](https://api.flutter.dev/flutter/rendering/RenderObject-class.html) subclass, which organizes its children in different slots. 
[TextSelectionDelegate](https://api.flutter.dev/flutter/services/TextSelectionDelegate-mixin.html)
    A mixin for manipulating the selection, provided for toolbar or shortcut keys. 
[TextSelectionHandleControls](https://api.flutter.dev/flutter/widgets/TextSelectionHandleControls-mixin.html)
    [TextSelectionControls](https://api.flutter.dev/flutter/widgets/TextSelectionControls-class.html) that specifically do not manage the toolbar in order to leave that to [EditableText.contextMenuBuilder](https://api.flutter.dev/flutter/widgets/EditableText/contextMenuBuilder.html). 
[TickerProviderStateMixin](https://api.flutter.dev/flutter/widgets/TickerProviderStateMixin-mixin.html)<T extends [StatefulWidget](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html)>
    Provides [Ticker](https://api.flutter.dev/flutter/scheduler/Ticker-class.html) objects that are configured to only tick while the current tree is enabled, as defined by [TickerMode](https://api.flutter.dev/flutter/widgets/TickerMode-class.html). 
[ViewportElementMixin](https://api.flutter.dev/flutter/widgets/ViewportElementMixin-mixin.html)
    A mixin that allows [Element](https://api.flutter.dev/flutter/widgets/Element-class.html)s containing [Viewport](https://api.flutter.dev/flutter/widgets/Viewport-class.html) like widgets to correctly modify the notification depth of a [ViewportNotificationMixin](https://api.flutter.dev/flutter/widgets/ViewportNotificationMixin-mixin.html). 
[ViewportNotificationMixin](https://api.flutter.dev/flutter/widgets/ViewportNotificationMixin-mixin.html)
    Mixin for [Notification](https://api.flutter.dev/flutter/widgets/Notification-class.html)s that track how many [RenderAbstractViewport](https://api.flutter.dev/flutter/rendering/RenderAbstractViewport-class.html) they have bubbled through. 
[WidgetInspectorService](https://api.flutter.dev/flutter/widgets/WidgetInspectorService-mixin.html)
    Service used by GUI tools to interact with the [WidgetInspector](https://api.flutter.dev/flutter/widgets/WidgetInspector-class.html). 
[WidgetsBinding](https://api.flutter.dev/flutter/widgets/WidgetsBinding-mixin.html)
    The glue between the widgets layer and the Flutter engine. 

Extensions

[StringCharacters](https://api.flutter.dev/flutter/characters/StringCharacters.html)

Constants

[factory](https://api.flutter.dev/flutter/meta/factory-constant.html) → const _Factory
    Used to annotate an instance or static method m. Indicates that m must either be abstract or must return a newly allocated object or null. In addition, every method that either implements or overrides m is implicitly annotated with this same annotation.
    _Factory()
[immutable](https://api.flutter.dev/flutter/meta/immutable-constant.html) → const [Immutable](https://api.flutter.dev/flutter/meta/Immutable-class.html)
    Used to annotate a class C. Indicates that C and all subtypes of C must be immutable.
    [Immutable](https://api.flutter.dev/flutter/meta/Immutable/Immutable.html)()
[kAlwaysCompleteAnimation](https://api.flutter.dev/flutter/animation/kAlwaysCompleteAnimation-constant.html) → const [Animation](https://api.flutter.dev/flutter/animation/Animation-class.html)<[double](https://api.flutter.dev/flutter/dart-core/double-class.html)>
    An animation that is always complete.
    _AlwaysCompleteAnimation()
[kAlwaysDismissedAnimation](https://api.flutter.dev/flutter/animation/kAlwaysDismissedAnimation-constant.html) → const [Animation](https://api.flutter.dev/flutter/animation/Animation-class.html)<[double](https://api.flutter.dev/flutter/dart-core/double-class.html)>
    An animation that is always dismissed.
    _AlwaysDismissedAnimation()
[kDefaultContentInsertionMimeTypes](https://api.flutter.dev/flutter/widgets/kDefaultContentInsertionMimeTypes-constant.html) → const [List](https://api.flutter.dev/flutter/dart-core/List-class.html)<[String](https://api.flutter.dev/flutter/dart-core/String-class.html)>
    The default mime types to be used when allowedMimeTypes is not provided.
    <String>['image/png', 'image/bmp', 'image/jpg', 'image/tiff', 'image/gif', 'image/jpeg', 'image/webp']
[kDefaultRouteTraversalEdgeBehavior](https://api.flutter.dev/flutter/widgets/kDefaultRouteTraversalEdgeBehavior-constant.html) → const [TraversalEdgeBehavior](https://api.flutter.dev/flutter/widgets/TraversalEdgeBehavior.html)
    The default value of [Navigator.routeTraversalEdgeBehavior](https://api.flutter.dev/flutter/widgets/Navigator/routeTraversalEdgeBehavior.html).
    kIsWeb ? TraversalEdgeBehavior.leaveFlutterView : TraversalEdgeBehavior.closedLoop
[mustCallSuper](https://api.flutter.dev/flutter/meta/mustCallSuper-constant.html) → const _MustCallSuper
    Used to annotate an instance member (method, getter, setter, operator, or field) m. Indicates that every invocation of a member that overrides m must also invoke m. In addition, every method that overrides m is implicitly annotated with this same annotation.
    _MustCallSuper()
[optionalTypeArgs](https://api.flutter.dev/flutter/meta/optionalTypeArgs-constant.html) → const _OptionalTypeArgs
    Used to annotate a class, mixin, extension, function, method, or typedef declaration C. Indicates that any type arguments declared on C are to be treated as optional.
    _OptionalTypeArgs()
[protected](https://api.flutter.dev/flutter/meta/protected-constant.html) → const _Protected
    Used to annotate an instance member in a class or mixin which is meant to be visible only within the declaring library, and to other instance members of the class or mixin, and their subtypes.
    _Protected()
[required](https://api.flutter.dev/flutter/meta/required-constant.html) → const [Required](https://api.flutter.dev/flutter/meta/Required-class.html)
    Used to annotate a named parameter p in a method or function f. Indicates that every invocation of f must include an argument corresponding to p, despite the fact that p would otherwise be an optional parameter.
    [Required](https://api.flutter.dev/flutter/meta/Required/Required.html)()
[staticIconProvider](https://api.flutter.dev/flutter/widgets/staticIconProvider-constant.html) → const [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)
    Annotation for classes that only provide static const [IconData](https://api.flutter.dev/flutter/widgets/IconData-class.html) instances.
    _StaticIconProvider()
[visibleForTesting](https://api.flutter.dev/flutter/meta/visibleForTesting-constant.html) → const _VisibleForTesting
    Used to annotate a declaration that was made public, so that it is more visible than otherwise necessary, to make code testable.
    _VisibleForTesting()
[widgetFactory](https://api.flutter.dev/flutter/widgets/widgetFactory-constant.html) → const _WidgetFactory
    Annotation which marks a function as a widget factory for the purpose of widget creation tracking.
    _WidgetFactory()

Properties

[debugCaptureShaderWarmUpImage](https://api.flutter.dev/flutter/painting/debugCaptureShaderWarmUpImage.html) ↔ [ShaderWarmUpImageCallback](https://api.flutter.dev/flutter/painting/ShaderWarmUpImageCallback.html)
    Called by [ShaderWarmUp.execute](https://api.flutter.dev/flutter/painting/ShaderWarmUp/execute.html) immediately after it creates an [Image](https://api.flutter.dev/flutter/dart-ui/Image-class.html).
    read / write
[debugCaptureShaderWarmUpPicture](https://api.flutter.dev/flutter/painting/debugCaptureShaderWarmUpPicture.html) ↔ [ShaderWarmUpPictureCallback](https://api.flutter.dev/flutter/painting/ShaderWarmUpPictureCallback.html)
    Called by [ShaderWarmUp.execute](https://api.flutter.dev/flutter/painting/ShaderWarmUp/execute.html) immediately after it creates a [Picture](https://api.flutter.dev/flutter/dart-ui/Picture-class.html).
    read / write
[debugDisableShadows](https://api.flutter.dev/flutter/painting/debugDisableShadows.html) ↔ [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Whether to replace all shadows with solid color blocks.
    read / write
[debugEnhanceBuildTimelineArguments](https://api.flutter.dev/flutter/widgets/debugEnhanceBuildTimelineArguments.html) ↔ [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Adds debugging information to [Timeline](https://api.flutter.dev/flutter/dart-developer/Timeline-class.html) events related to [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) builds.
    read / write
[debugFocusChanges](https://api.flutter.dev/flutter/widgets/debugFocusChanges.html) ↔ [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Setting to true will cause extensive logging to occur when focus changes occur.
    read / write
[debugHighlightDeprecatedWidgets](https://api.flutter.dev/flutter/widgets/debugHighlightDeprecatedWidgets.html) ↔ [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Show banners for deprecated widgets.
    read / write
[debugImageOverheadAllowance](https://api.flutter.dev/flutter/painting/debugImageOverheadAllowance.html) ↔ [int](https://api.flutter.dev/flutter/dart-core/int-class.html)
    The number of bytes an image must use before it triggers inversion when [debugInvertOversizedImages](https://api.flutter.dev/flutter/painting/debugInvertOversizedImages.html) is true.
    read / write
[debugInvertOversizedImages](https://api.flutter.dev/flutter/painting/debugInvertOversizedImages.html) ↔ [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    If true, the framework will color invert and horizontally flip images that have been decoded to a size taking at least [debugImageOverheadAllowance](https://api.flutter.dev/flutter/painting/debugImageOverheadAllowance.html) bytes more than necessary.
    read / write
[debugNetworkImageHttpClientProvider](https://api.flutter.dev/flutter/painting/debugNetworkImageHttpClientProvider.html) ↔ [HttpClientProvider](https://api.flutter.dev/flutter/painting/HttpClientProvider.html)?
    Provider from which [NetworkImage](https://api.flutter.dev/flutter/painting/NetworkImage-class.html) will get its [HttpClient](https://api.flutter.dev/flutter/dart-io/HttpClient-class.html) in debug builds.
    read / write
[debugOnPaintImage](https://api.flutter.dev/flutter/painting/debugOnPaintImage.html) ↔ [PaintImageCallback](https://api.flutter.dev/flutter/painting/PaintImageCallback.html)?
    If not null, called when the framework is about to paint an [Image](https://api.flutter.dev/flutter/dart-ui/Image-class.html) to a [Canvas](https://api.flutter.dev/flutter/dart-ui/Canvas-class.html) with an [ImageSizeInfo](https://api.flutter.dev/flutter/painting/ImageSizeInfo-class.html) that contains the decoded size of the image as well as its output size.
    read / write
[debugOnRebuildDirtyWidget](https://api.flutter.dev/flutter/widgets/debugOnRebuildDirtyWidget.html) ↔ [RebuildDirtyWidgetCallback](https://api.flutter.dev/flutter/widgets/RebuildDirtyWidgetCallback.html)?
    Callback invoked for every dirty widget built each frame.
    read / write
[debugPrint](https://api.flutter.dev/flutter/foundation/debugPrint.html) ↔ [DebugPrintCallback](https://api.flutter.dev/flutter/foundation/DebugPrintCallback.html)
    Prints a message to the console, which you can access using the "flutter" tool's "logs" command ("flutter logs").
    read / write
[debugPrintBuildScope](https://api.flutter.dev/flutter/widgets/debugPrintBuildScope.html) ↔ [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Log all calls to [BuildOwner.buildScope](https://api.flutter.dev/flutter/widgets/BuildOwner/buildScope.html).
    read / write
[debugPrintGlobalKeyedWidgetLifecycle](https://api.flutter.dev/flutter/widgets/debugPrintGlobalKeyedWidgetLifecycle.html) ↔ [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Log when widgets with global keys are deactivated and log when they are reactivated (retaken).
    read / write
[debugPrintRebuildDirtyWidgets](https://api.flutter.dev/flutter/widgets/debugPrintRebuildDirtyWidgets.html) ↔ [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Log the dirty widgets that are built each frame.
    read / write
[debugPrintScheduleBuildForStacks](https://api.flutter.dev/flutter/widgets/debugPrintScheduleBuildForStacks.html) ↔ [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Log the call stacks that mark widgets as needing to be rebuilt.
    read / write
[debugProfileBuildsEnabled](https://api.flutter.dev/flutter/widgets/debugProfileBuildsEnabled.html) ↔ [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Adds [Timeline](https://api.flutter.dev/flutter/dart-developer/Timeline-class.html) events for every Widget built.
    read / write
[debugProfileBuildsEnabledUserWidgets](https://api.flutter.dev/flutter/widgets/debugProfileBuildsEnabledUserWidgets.html) ↔ [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Adds [Timeline](https://api.flutter.dev/flutter/dart-developer/Timeline-class.html) events for every user-created [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) built.
    read / write
[emptyTextSelectionControls](https://api.flutter.dev/flutter/widgets/emptyTextSelectionControls.html) → [TextSelectionControls](https://api.flutter.dev/flutter/widgets/TextSelectionControls-class.html)
    Text selection controls that do not show any toolbars or handles.
    final
[imageCache](https://api.flutter.dev/flutter/painting/imageCache.html) → [ImageCache](https://api.flutter.dev/flutter/painting/ImageCache-class.html)
    The singleton that implements the Flutter framework's image cache.
    read-only
[primaryFocus](https://api.flutter.dev/flutter/widgets/primaryFocus.html) → [FocusNode](https://api.flutter.dev/flutter/widgets/FocusNode-class.html)?
    Provides convenient access to the current [FocusManager.primaryFocus](https://api.flutter.dev/flutter/widgets/FocusManager/primaryFocus.html) from the [WidgetsBinding](https://api.flutter.dev/flutter/widgets/WidgetsBinding-mixin.html) instance.
    read-only

Functions

[applyBoxFit](https://api.flutter.dev/flutter/painting/applyBoxFit.html)([BoxFit](https://api.flutter.dev/flutter/painting/BoxFit.html) fit, [Size](https://api.flutter.dev/flutter/dart-ui/Size-class.html) inputSize, [Size](https://api.flutter.dev/flutter/dart-ui/Size-class.html) outputSize) → [FittedSizes](https://api.flutter.dev/flutter/painting/FittedSizes-class.html)
    Apply a [BoxFit](https://api.flutter.dev/flutter/painting/BoxFit.html) value. 
[axisDirectionIsReversed](https://api.flutter.dev/flutter/painting/axisDirectionIsReversed.html)([AxisDirection](https://api.flutter.dev/flutter/painting/AxisDirection.html) axisDirection) → [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Returns whether traveling along the given axis direction visits coordinates along that axis in numerically decreasing order. 
[axisDirectionToAxis](https://api.flutter.dev/flutter/painting/axisDirectionToAxis.html)([AxisDirection](https://api.flutter.dev/flutter/painting/AxisDirection.html) axisDirection) → [Axis](https://api.flutter.dev/flutter/painting/Axis.html)
    Returns the [Axis](https://api.flutter.dev/flutter/painting/Axis.html) that contains the given [AxisDirection](https://api.flutter.dev/flutter/painting/AxisDirection.html). 
[basicLocaleListResolution](https://api.flutter.dev/flutter/widgets/basicLocaleListResolution.html)([List](https://api.flutter.dev/flutter/dart-core/List-class.html)<[Locale](https://api.flutter.dev/flutter/dart-ui/Locale-class.html)>? preferredLocales, [Iterable](https://api.flutter.dev/flutter/dart-core/Iterable-class.html)<[Locale](https://api.flutter.dev/flutter/dart-ui/Locale-class.html)> supportedLocales) → [Locale](https://api.flutter.dev/flutter/dart-ui/Locale-class.html)
    The default locale resolution algorithm. 
[buildTextSpanWithSpellCheckSuggestions](https://api.flutter.dev/flutter/widgets/buildTextSpanWithSpellCheckSuggestions.html)([TextEditingValue](https://api.flutter.dev/flutter/services/TextEditingValue-class.html) value, [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) composingWithinCurrentTextRange, [TextStyle](https://api.flutter.dev/flutter/painting/TextStyle-class.html)? style, [TextStyle](https://api.flutter.dev/flutter/painting/TextStyle-class.html) misspelledTextStyle, [SpellCheckResults](https://api.flutter.dev/flutter/services/SpellCheckResults-class.html) spellCheckResults) → [TextSpan](https://api.flutter.dev/flutter/painting/TextSpan-class.html)
    Builds the [TextSpan](https://api.flutter.dev/flutter/painting/TextSpan-class.html) tree given the current state of the text input and spell check results. 
[childDragAnchorStrategy](https://api.flutter.dev/flutter/widgets/childDragAnchorStrategy.html)([Draggable](https://api.flutter.dev/flutter/widgets/Draggable-class.html)<[Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)> draggable, [BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [Offset](https://api.flutter.dev/flutter/dart-ui/Offset-class.html) position) → [Offset](https://api.flutter.dev/flutter/dart-ui/Offset-class.html)
    Display the feedback anchored at the position of the original child. 
[combineKeyEventResults](https://api.flutter.dev/flutter/widgets/combineKeyEventResults.html)([Iterable](https://api.flutter.dev/flutter/dart-core/Iterable-class.html)<[KeyEventResult](https://api.flutter.dev/flutter/widgets/KeyEventResult.html)> results) → [KeyEventResult](https://api.flutter.dev/flutter/widgets/KeyEventResult.html)
    Combine the results returned by multiple [FocusOnKeyCallback](https://api.flutter.dev/flutter/widgets/FocusOnKeyCallback.html)s or [FocusOnKeyEventCallback](https://api.flutter.dev/flutter/widgets/FocusOnKeyEventCallback.html)s. 
[combineSemanticsInfo](https://api.flutter.dev/flutter/painting/combineSemanticsInfo.html)([List](https://api.flutter.dev/flutter/dart-core/List-class.html)<[InlineSpanSemanticsInformation](https://api.flutter.dev/flutter/painting/InlineSpanSemanticsInformation-class.html)> infoList) → [List](https://api.flutter.dev/flutter/dart-core/List-class.html)<[InlineSpanSemanticsInformation](https://api.flutter.dev/flutter/painting/InlineSpanSemanticsInformation-class.html)>
    Combines _semanticsInfo entries where permissible. 
[createLocalImageConfiguration](https://api.flutter.dev/flutter/widgets/createLocalImageConfiguration.html)([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, {[Size](https://api.flutter.dev/flutter/dart-ui/Size-class.html)? size}) → [ImageConfiguration](https://api.flutter.dev/flutter/painting/ImageConfiguration-class.html)
    Creates an [ImageConfiguration](https://api.flutter.dev/flutter/painting/ImageConfiguration-class.html) based on the given [BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) (and optionally size). 
[createTilingInfo](https://api.flutter.dev/flutter/painting/createTilingInfo.html)([ImageRepeat](https://api.flutter.dev/flutter/painting/ImageRepeat.html) repeat, [Rect](https://api.flutter.dev/flutter/dart-ui/Rect-class.html) rect, [Rect](https://api.flutter.dev/flutter/dart-ui/Rect-class.html) destinationRect, [Rect](https://api.flutter.dev/flutter/dart-ui/Rect-class.html) sourceRect) → [ImageTilingInfo](https://api.flutter.dev/flutter/painting/ImageTilingInfo-class.html)
    Create the [ImageTilingInfo](https://api.flutter.dev/flutter/painting/ImageTilingInfo-class.html) for a given [ImageRepeat](https://api.flutter.dev/flutter/painting/ImageRepeat.html), canvas rect, destinationRect, and sourceRect. 
[debugAssertAllPaintingVarsUnset](https://api.flutter.dev/flutter/painting/debugAssertAllPaintingVarsUnset.html)([String](https://api.flutter.dev/flutter/dart-core/String-class.html) reason, {[bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) debugDisableShadowsOverride = false}) → [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Returns true if none of the painting library debug variables have been changed. 
[debugAssertAllWidgetVarsUnset](https://api.flutter.dev/flutter/widgets/debugAssertAllWidgetVarsUnset.html)([String](https://api.flutter.dev/flutter/dart-core/String-class.html) reason) → [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Returns true if none of the widget library debug variables have been changed. 
[debugCheckHasDirectionality](https://api.flutter.dev/flutter/widgets/debugCheckHasDirectionality.html)([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, {[String](https://api.flutter.dev/flutter/dart-core/String-class.html)? why, [String](https://api.flutter.dev/flutter/dart-core/String-class.html)? hint, [String](https://api.flutter.dev/flutter/dart-core/String-class.html)? alternative}) → [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Asserts that the given context has a [Directionality](https://api.flutter.dev/flutter/widgets/Directionality-class.html) ancestor. 
[debugCheckHasMediaQuery](https://api.flutter.dev/flutter/widgets/debugCheckHasMediaQuery.html)([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context) → [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Asserts that the given context has a [MediaQuery](https://api.flutter.dev/flutter/widgets/MediaQuery-class.html) ancestor. 
[debugCheckHasOverlay](https://api.flutter.dev/flutter/widgets/debugCheckHasOverlay.html)([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context) → [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Asserts that the given context has an [Overlay](https://api.flutter.dev/flutter/widgets/Overlay-class.html) ancestor. 
[debugCheckHasTable](https://api.flutter.dev/flutter/widgets/debugCheckHasTable.html)([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context) → [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Asserts that the given context has a [Table](https://api.flutter.dev/flutter/widgets/Table-class.html) ancestor. 
[debugCheckHasWidgetsLocalizations](https://api.flutter.dev/flutter/widgets/debugCheckHasWidgetsLocalizations.html)([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context) → [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Asserts that the given context has a [Localizations](https://api.flutter.dev/flutter/widgets/Localizations-class.html) ancestor that contains a [WidgetsLocalizations](https://api.flutter.dev/flutter/widgets/WidgetsLocalizations-class.html) delegate. 
[debugChildrenHaveDuplicateKeys](https://api.flutter.dev/flutter/widgets/debugChildrenHaveDuplicateKeys.html)([Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) parent, [Iterable](https://api.flutter.dev/flutter/dart-core/Iterable-class.html)<[Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html)> children, {[String](https://api.flutter.dev/flutter/dart-core/String-class.html)? message}) → [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Asserts if the given child list contains any duplicate non-null keys. 
[debugDescribeFocusTree](https://api.flutter.dev/flutter/widgets/debugDescribeFocusTree.html)() → [String](https://api.flutter.dev/flutter/dart-core/String-class.html)
    Returns a text representation of the current focus tree, along with the current attributes on each node. 
[debugDescribeTransform](https://api.flutter.dev/flutter/painting/debugDescribeTransform.html)([Matrix4](https://api.flutter.dev/flutter/vector_math_64/Matrix4-class.html)? transform) → [List](https://api.flutter.dev/flutter/dart-core/List-class.html)<[String](https://api.flutter.dev/flutter/dart-core/String-class.html)>
    Returns a list of strings representing the given transform in a format useful for [TransformProperty](https://api.flutter.dev/flutter/painting/TransformProperty-class.html). 
[debugDumpApp](https://api.flutter.dev/flutter/widgets/debugDumpApp.html)() → void
    Print a string representation of the currently running app. 
[debugDumpFocusTree](https://api.flutter.dev/flutter/widgets/debugDumpFocusTree.html)() → void
    Prints a text representation of the current focus tree, along with the current attributes on each node. 
[debugDumpLayerTree](https://api.flutter.dev/flutter/rendering/debugDumpLayerTree.html)() → void
    Prints a textual representation of the entire layer tree. 
[debugDumpRenderTree](https://api.flutter.dev/flutter/rendering/debugDumpRenderTree.html)() → void
    Prints a textual representation of the entire render tree. 
[debugFlushLastFrameImageSizeInfo](https://api.flutter.dev/flutter/painting/debugFlushLastFrameImageSizeInfo.html)() → void
    Flushes inter-frame tracking of image size information from [paintImage](https://api.flutter.dev/flutter/painting/paintImage.html). 
[debugIsLocalCreationLocation](https://api.flutter.dev/flutter/widgets/debugIsLocalCreationLocation.html)([Object](https://api.flutter.dev/flutter/dart-core/Object-class.html) object) → [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Returns if an object is user created. 
[debugIsWidgetLocalCreation](https://api.flutter.dev/flutter/widgets/debugIsWidgetLocalCreation.html)([Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) widget) → [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Returns true if a [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) is user created. 
[debugItemsHaveDuplicateKeys](https://api.flutter.dev/flutter/widgets/debugItemsHaveDuplicateKeys.html)([Iterable](https://api.flutter.dev/flutter/dart-core/Iterable-class.html)<[Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html)> items) → [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    Asserts if the given list of items contains any duplicate non-null keys. 
[debugPrintStack](https://api.flutter.dev/flutter/foundation/debugPrintStack.html)({[StackTrace](https://api.flutter.dev/flutter/dart-core/StackTrace-class.html)? stackTrace, [String](https://api.flutter.dev/flutter/dart-core/String-class.html)? label, [int](https://api.flutter.dev/flutter/dart-core/int-class.html)? maxFrames}) → void
    Dump the stack to the console using [debugPrint](https://api.flutter.dev/flutter/foundation/debugPrint.html) and [FlutterError.defaultStackFilter](https://api.flutter.dev/flutter/foundation/FlutterError/defaultStackFilter.html). 
[debugTransformDebugCreator](https://api.flutter.dev/flutter/widgets/debugTransformDebugCreator.html)([Iterable](https://api.flutter.dev/flutter/dart-core/Iterable-class.html)<[DiagnosticsNode](https://api.flutter.dev/flutter/foundation/DiagnosticsNode-class.html)> properties) → [Iterable](https://api.flutter.dev/flutter/dart-core/Iterable-class.html)<[DiagnosticsNode](https://api.flutter.dev/flutter/foundation/DiagnosticsNode-class.html)>
    Transformer to parse and gather information about [DiagnosticsDebugCreator](https://api.flutter.dev/flutter/rendering/DiagnosticsDebugCreator-class.html). 
[debugWidgetBuilderValue](https://api.flutter.dev/flutter/widgets/debugWidgetBuilderValue.html)([Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) widget, [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html)? built) → void
    Asserts that the built widget is not null. 
[decodeImageFromList](https://api.flutter.dev/flutter/painting/decodeImageFromList.html)([Uint8List](https://api.flutter.dev/flutter/dart-typed_data/Uint8List-class.html) bytes) → [Future](https://api.flutter.dev/flutter/dart-async/Future-class.html)<[Image](https://api.flutter.dev/flutter/dart-ui/Image-class.html)>
    Creates an image from a list of bytes. 
[defaultScrollNotificationPredicate](https://api.flutter.dev/flutter/widgets/defaultScrollNotificationPredicate.html)([ScrollNotification](https://api.flutter.dev/flutter/widgets/ScrollNotification-class.html) notification) → [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    A [ScrollNotificationPredicate](https://api.flutter.dev/flutter/widgets/ScrollNotificationPredicate.html) that checks whether notification.depth == 0, which means that the notification did not bubble through any intervening scrolling widgets. 
[flipAxis](https://api.flutter.dev/flutter/painting/flipAxis.html)([Axis](https://api.flutter.dev/flutter/painting/Axis.html) direction) → [Axis](https://api.flutter.dev/flutter/painting/Axis.html)
    Returns the opposite of the given [Axis](https://api.flutter.dev/flutter/painting/Axis.html). 
[flipAxisDirection](https://api.flutter.dev/flutter/painting/flipAxisDirection.html)([AxisDirection](https://api.flutter.dev/flutter/painting/AxisDirection.html) axisDirection) → [AxisDirection](https://api.flutter.dev/flutter/painting/AxisDirection.html)
    Returns the opposite of the given [AxisDirection](https://api.flutter.dev/flutter/painting/AxisDirection.html). 
[getAxisDirectionFromAxisReverseAndDirectionality](https://api.flutter.dev/flutter/widgets/getAxisDirectionFromAxisReverseAndDirectionality.html)([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [Axis](https://api.flutter.dev/flutter/painting/Axis.html) axis, [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) reverse) → [AxisDirection](https://api.flutter.dev/flutter/painting/AxisDirection.html)
    Returns the [AxisDirection](https://api.flutter.dev/flutter/painting/AxisDirection.html) in the given [Axis](https://api.flutter.dev/flutter/painting/Axis.html) in the current [Directionality](https://api.flutter.dev/flutter/widgets/Directionality-class.html) (or the reverse if reverse is true). 
[hashList](https://api.flutter.dev/flutter/dart-ui/hashList.html)([Iterable](https://api.flutter.dev/flutter/dart-core/Iterable-class.html)<[Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)?>? arguments) → [int](https://api.flutter.dev/flutter/dart-core/int-class.html)
    Combine the [Object.hashCode](https://api.flutter.dev/flutter/dart-core/Object/hashCode.html) values of an arbitrary number of objects from an [Iterable](https://api.flutter.dev/flutter/dart-core/Iterable-class.html) into one value. This function will return the same value if given null as if given an empty list. 
[hashValues](https://api.flutter.dev/flutter/dart-ui/hashValues.html)([Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg01, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg02, [[Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg03 = _hashEnd, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg04 = _hashEnd, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg05 = _hashEnd, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg06 = _hashEnd, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg07 = _hashEnd, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg08 = _hashEnd, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg09 = _hashEnd, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg10 = _hashEnd, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg11 = _hashEnd, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg12 = _hashEnd, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg13 = _hashEnd, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg14 = _hashEnd, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg15 = _hashEnd, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg16 = _hashEnd, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg17 = _hashEnd, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg18 = _hashEnd, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg19 = _hashEnd, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arg20 = _hashEnd]) → [int](https://api.flutter.dev/flutter/dart-core/int-class.html)
    Combine up to twenty objects' hash codes into one value. 
[intentForMacOSSelector](https://api.flutter.dev/flutter/widgets/intentForMacOSSelector.html)([String](https://api.flutter.dev/flutter/dart-core/String-class.html) selectorName) → [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html)?
    Maps the selector from NSStandardKeyBindingResponding to the Intent if the selector is recognized. 
[paintBorder](https://api.flutter.dev/flutter/painting/paintBorder.html)([Canvas](https://api.flutter.dev/flutter/dart-ui/Canvas-class.html) canvas, [Rect](https://api.flutter.dev/flutter/dart-ui/Rect-class.html) rect, {[BorderSide](https://api.flutter.dev/flutter/painting/BorderSide-class.html) top = BorderSide.none, [BorderSide](https://api.flutter.dev/flutter/painting/BorderSide-class.html) right = BorderSide.none, [BorderSide](https://api.flutter.dev/flutter/painting/BorderSide-class.html) bottom = BorderSide.none, [BorderSide](https://api.flutter.dev/flutter/painting/BorderSide-class.html) left = BorderSide.none}) → void
    Paints a border around the given rectangle on the canvas. 
[paintImage](https://api.flutter.dev/flutter/painting/paintImage.html)({required [Canvas](https://api.flutter.dev/flutter/dart-ui/Canvas-class.html) canvas, required [Rect](https://api.flutter.dev/flutter/dart-ui/Rect-class.html) rect, required [Image](https://api.flutter.dev/flutter/dart-ui/Image-class.html) image, [String](https://api.flutter.dev/flutter/dart-core/String-class.html)? debugImageLabel, [double](https://api.flutter.dev/flutter/dart-core/double-class.html) scale = 1.0, [double](https://api.flutter.dev/flutter/dart-core/double-class.html) opacity = 1.0, [ColorFilter](https://api.flutter.dev/flutter/dart-ui/ColorFilter-class.html)? colorFilter, [BoxFit](https://api.flutter.dev/flutter/painting/BoxFit.html)? fit, [Alignment](https://api.flutter.dev/flutter/painting/Alignment-class.html) alignment = Alignment.center, [Rect](https://api.flutter.dev/flutter/dart-ui/Rect-class.html)? centerSlice, [ImageRepeat](https://api.flutter.dev/flutter/painting/ImageRepeat.html) repeat = ImageRepeat.noRepeat, [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) flipHorizontally = false, [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) invertColors = false, [FilterQuality](https://api.flutter.dev/flutter/dart-ui/FilterQuality.html) filterQuality = FilterQuality.low, [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) isAntiAlias = false}) → void
    Paints an image into the given rectangle on the canvas. 
[paintZigZag](https://api.flutter.dev/flutter/painting/paintZigZag.html)([Canvas](https://api.flutter.dev/flutter/dart-ui/Canvas-class.html) canvas, [Paint](https://api.flutter.dev/flutter/dart-ui/Paint-class.html) paint, [Offset](https://api.flutter.dev/flutter/dart-ui/Offset-class.html) start, [Offset](https://api.flutter.dev/flutter/dart-ui/Offset-class.html) end, [int](https://api.flutter.dev/flutter/dart-core/int-class.html) zigs, [double](https://api.flutter.dev/flutter/dart-core/double-class.html) width) → void
    Draw a line between two points, which cuts diagonally back and forth across the line that connects the two points. 
[pointerDragAnchorStrategy](https://api.flutter.dev/flutter/widgets/pointerDragAnchorStrategy.html)([Draggable](https://api.flutter.dev/flutter/widgets/Draggable-class.html)<[Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)> draggable, [BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [Offset](https://api.flutter.dev/flutter/dart-ui/Offset-class.html) position) → [Offset](https://api.flutter.dev/flutter/dart-ui/Offset-class.html)
    Display the feedback anchored at the position of the touch that started the drag. 
[positionDependentBox](https://api.flutter.dev/flutter/painting/positionDependentBox.html)({required [Size](https://api.flutter.dev/flutter/dart-ui/Size-class.html) size, required [Size](https://api.flutter.dev/flutter/dart-ui/Size-class.html) childSize, required [Offset](https://api.flutter.dev/flutter/dart-ui/Offset-class.html) target, required [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) preferBelow, [double](https://api.flutter.dev/flutter/dart-core/double-class.html) verticalOffset = 0.0, [double](https://api.flutter.dev/flutter/dart-core/double-class.html) margin = 10.0}) → [Offset](https://api.flutter.dev/flutter/dart-ui/Offset-class.html)
    Position a child box within a container box, either above or below a target point. 
[precacheImage](https://api.flutter.dev/flutter/widgets/precacheImage.html)([ImageProvider](https://api.flutter.dev/flutter/painting/ImageProvider-class.html)<[Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)> provider, [BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, {[Size](https://api.flutter.dev/flutter/dart-ui/Size-class.html)? size, [ImageErrorListener](https://api.flutter.dev/flutter/painting/ImageErrorListener.html)? onError}) → [Future](https://api.flutter.dev/flutter/dart-async/Future-class.html)<void>
    Prefetches an image into the image cache. 
[runApp](https://api.flutter.dev/flutter/widgets/runApp.html)([Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) app) → void
    Inflate the given widget and attach it to the screen. 
[showGeneralDialog](https://api.flutter.dev/flutter/widgets/showGeneralDialog.html)<T extends [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)?>({required [BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, required [RoutePageBuilder](https://api.flutter.dev/flutter/widgets/RoutePageBuilder.html) pageBuilder, [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) barrierDismissible = false, [String](https://api.flutter.dev/flutter/dart-core/String-class.html)? barrierLabel, [Color](https://api.flutter.dev/flutter/dart-ui/Color-class.html) barrierColor = const Color(0x80000000), [Duration](https://api.flutter.dev/flutter/dart-core/Duration-class.html) transitionDuration = const Duration(milliseconds: 200), [RouteTransitionsBuilder](https://api.flutter.dev/flutter/widgets/RouteTransitionsBuilder.html)? transitionBuilder, [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) useRootNavigator = true, [RouteSettings](https://api.flutter.dev/flutter/widgets/RouteSettings-class.html)? routeSettings, [Offset](https://api.flutter.dev/flutter/dart-ui/Offset-class.html)? anchorPoint}) → [Future](https://api.flutter.dev/flutter/dart-async/Future-class.html)<T?>
    Displays a dialog above the current contents of the app. 
[textDirectionToAxisDirection](https://api.flutter.dev/flutter/painting/textDirectionToAxisDirection.html)([TextDirection](https://api.flutter.dev/flutter/dart-ui/TextDirection.html) textDirection) → [AxisDirection](https://api.flutter.dev/flutter/painting/AxisDirection.html)
    Returns the [AxisDirection](https://api.flutter.dev/flutter/painting/AxisDirection.html) in which reading occurs in the given [TextDirection](https://api.flutter.dev/flutter/dart-ui/TextDirection.html). 

Enums

[AndroidOverscrollIndicator](https://api.flutter.dev/flutter/widgets/AndroidOverscrollIndicator.html)
    Types of overscroll indicators supported by [TargetPlatform.android](https://api.flutter.dev/flutter/foundation/TargetPlatform.html). 
[AnimationBehavior](https://api.flutter.dev/flutter/animation/AnimationBehavior.html)
    Configures how an [AnimationController](https://api.flutter.dev/flutter/animation/AnimationController-class.html) behaves when animations are disabled. 
[AnimationStatus](https://api.flutter.dev/flutter/animation/AnimationStatus.html)
    The status of an animation. 
[AppLifecycleState](https://api.flutter.dev/flutter/dart-ui/AppLifecycleState.html)
    States that an application can be in. 
[AutofillContextAction](https://api.flutter.dev/flutter/widgets/AutofillContextAction.html)
    Predefined autofill context clean up actions. 
[AutovalidateMode](https://api.flutter.dev/flutter/widgets/AutovalidateMode.html)
    Used to configure the auto validation of [FormField](https://api.flutter.dev/flutter/widgets/FormField-class.html) and [Form](https://api.flutter.dev/flutter/widgets/Form-class.html) widgets. 
[Axis](https://api.flutter.dev/flutter/painting/Axis.html)
    The two cardinal directions in two dimensions. 
[AxisDirection](https://api.flutter.dev/flutter/painting/AxisDirection.html)
    A direction along either the horizontal or vertical [Axis](https://api.flutter.dev/flutter/painting/Axis.html) in which the origin, or zero position, is determined. 
[BannerLocation](https://api.flutter.dev/flutter/widgets/BannerLocation.html)
    Where to show a [Banner](https://api.flutter.dev/flutter/widgets/Banner-class.html). 
[BlendMode](https://api.flutter.dev/flutter/dart-ui/BlendMode.html)
    Algorithms to use when painting on the canvas. 
[BlurStyle](https://api.flutter.dev/flutter/dart-ui/BlurStyle.html)
    Styles to use for blurs in [MaskFilter](https://api.flutter.dev/flutter/dart-ui/MaskFilter-class.html) objects. 
[BorderStyle](https://api.flutter.dev/flutter/painting/BorderStyle.html)
    The style of line to draw for a [BorderSide](https://api.flutter.dev/flutter/painting/BorderSide-class.html) in a [Border](https://api.flutter.dev/flutter/painting/Border-class.html). 
[BoxFit](https://api.flutter.dev/flutter/painting/BoxFit.html)
    How a box should be inscribed into another box. 
[BoxShape](https://api.flutter.dev/flutter/painting/BoxShape.html)
    The shape to use when rendering a [Border](https://api.flutter.dev/flutter/painting/Border-class.html) or [BoxDecoration](https://api.flutter.dev/flutter/painting/BoxDecoration-class.html). 
[Clip](https://api.flutter.dev/flutter/dart-ui/Clip.html)
    Different ways to clip a widget's content. 
[ClipboardStatus](https://api.flutter.dev/flutter/widgets/ClipboardStatus.html)
    An enumeration of the status of the content on the user's clipboard. 
[ConnectionState](https://api.flutter.dev/flutter/widgets/ConnectionState.html)
    The state of connection to an asynchronous computation. 
[ContextMenuButtonType](https://api.flutter.dev/flutter/widgets/ContextMenuButtonType.html)
    The buttons that can appear in a context menu by default. 
[CrossAxisAlignment](https://api.flutter.dev/flutter/rendering/CrossAxisAlignment.html)
    How the children should be placed along the cross axis in a flex layout. 
[CrossFadeState](https://api.flutter.dev/flutter/widgets/CrossFadeState.html)
    Specifies which of two children to show. See [AnimatedCrossFade](https://api.flutter.dev/flutter/widgets/AnimatedCrossFade-class.html). 
[DecorationPosition](https://api.flutter.dev/flutter/rendering/DecorationPosition.html)
    Where to paint a box decoration. 
[DiagnosticLevel](https://api.flutter.dev/flutter/foundation/DiagnosticLevel.html)
    The various priority levels used to filter which diagnostics are shown and omitted. 
[DismissDirection](https://api.flutter.dev/flutter/widgets/DismissDirection.html)
    The direction in which a [Dismissible](https://api.flutter.dev/flutter/widgets/Dismissible-class.html) can be dismissed. 
[FilterQuality](https://api.flutter.dev/flutter/dart-ui/FilterQuality.html)
    Quality levels for image sampling in [ImageFilter](https://api.flutter.dev/flutter/dart-ui/ImageFilter-class.html) and [Shader](https://api.flutter.dev/flutter/dart-ui/Shader-class.html) objects that sample images and for [Canvas](https://api.flutter.dev/flutter/dart-ui/Canvas-class.html) operations that render images. 
[FlexFit](https://api.flutter.dev/flutter/rendering/FlexFit.html)
    How the child is inscribed into the available space. 
[FlutterLogoStyle](https://api.flutter.dev/flutter/painting/FlutterLogoStyle.html)
    Possible ways to draw Flutter's logo. 
[FocusHighlightMode](https://api.flutter.dev/flutter/widgets/FocusHighlightMode.html)
    An enum to describe which kind of focus highlight behavior to use when displaying focus information. 
[FocusHighlightStrategy](https://api.flutter.dev/flutter/widgets/FocusHighlightStrategy.html)
    An enum to describe how the current value of [FocusManager.highlightMode](https://api.flutter.dev/flutter/widgets/FocusManager/highlightMode.html) is determined. The strategy is set on [FocusManager.highlightStrategy](https://api.flutter.dev/flutter/widgets/FocusManager/highlightStrategy.html). 
[FontStyle](https://api.flutter.dev/flutter/dart-ui/FontStyle.html)
    Whether to slant the glyphs in the font 
[GrowthDirection](https://api.flutter.dev/flutter/rendering/GrowthDirection.html)
    The direction in which a sliver's contents are ordered, relative to the scroll offset axis. 
[HeroFlightDirection](https://api.flutter.dev/flutter/widgets/HeroFlightDirection.html)
    Direction of the hero's flight based on the navigation operation. 
[HitTestBehavior](https://api.flutter.dev/flutter/rendering/HitTestBehavior.html)
    How to behave during hit tests. 
[ImageRepeat](https://api.flutter.dev/flutter/painting/ImageRepeat.html)
    How to paint any portions of a box not covered by an image. 
[KeyEventResult](https://api.flutter.dev/flutter/widgets/KeyEventResult.html)
    An enum that describes how to handle a key event handled by a [FocusOnKeyCallback](https://api.flutter.dev/flutter/widgets/FocusOnKeyCallback.html) or [FocusOnKeyEventCallback](https://api.flutter.dev/flutter/widgets/FocusOnKeyEventCallback.html). 
[MainAxisAlignment](https://api.flutter.dev/flutter/rendering/MainAxisAlignment.html)
    How the children should be placed along the main axis in a flex layout. 
[MainAxisSize](https://api.flutter.dev/flutter/rendering/MainAxisSize.html)
    How much space should be occupied in the main axis. 
[NavigationMode](https://api.flutter.dev/flutter/widgets/NavigationMode.html)
    Describes the navigation mode to be set by a [MediaQuery](https://api.flutter.dev/flutter/widgets/MediaQuery-class.html) widget. 
[Orientation](https://api.flutter.dev/flutter/widgets/Orientation.html)
    Whether in portrait or landscape. 
[OverflowBarAlignment](https://api.flutter.dev/flutter/widgets/OverflowBarAlignment.html)
    Defines the horizontal alignment of [OverflowBar](https://api.flutter.dev/flutter/widgets/OverflowBar-class.html) children when they're laid out in an overflow column. 
[PaintingStyle](https://api.flutter.dev/flutter/dart-ui/PaintingStyle.html)
    Strategies for painting shapes and paths on a canvas. 
[PanAxis](https://api.flutter.dev/flutter/widgets/PanAxis.html)
    This enum is used to specify the behavior of the [InteractiveViewer](https://api.flutter.dev/flutter/widgets/InteractiveViewer-class.html) when the user drags the viewport. 
[PathFillType](https://api.flutter.dev/flutter/dart-ui/PathFillType.html)
    Determines the winding rule that decides how the interior of a [Path](https://api.flutter.dev/flutter/dart-ui/Path-class.html) is calculated. 
[PathOperation](https://api.flutter.dev/flutter/dart-ui/PathOperation.html)
    Strategies for combining paths. 
[PlaceholderAlignment](https://api.flutter.dev/flutter/dart-ui/PlaceholderAlignment.html)
    Where to vertically align the placeholder relative to the surrounding text. 
[PlatformProvidedMenuItemType](https://api.flutter.dev/flutter/widgets/PlatformProvidedMenuItemType.html)
    The list of possible platform provided, prebuilt menus for use in a [PlatformMenuBar](https://api.flutter.dev/flutter/widgets/PlatformMenuBar-class.html). 
[RenderComparison](https://api.flutter.dev/flutter/painting/RenderComparison.html)
    The description of the difference between two objects, in the context of how it will affect the rendering. 
[ResizeImagePolicy](https://api.flutter.dev/flutter/painting/ResizeImagePolicy.html)
    Configures the behavior for [ResizeImage](https://api.flutter.dev/flutter/painting/ResizeImage-class.html). 
[RouteInformationReportingType](https://api.flutter.dev/flutter/widgets/RouteInformationReportingType.html)
    The [Router](https://api.flutter.dev/flutter/widgets/Router-class.html)'s intention when it reports a new [RouteInformation](https://api.flutter.dev/flutter/widgets/RouteInformation-class.html) to the [RouteInformationProvider](https://api.flutter.dev/flutter/widgets/RouteInformationProvider-class.html). 
[RoutePopDisposition](https://api.flutter.dev/flutter/widgets/RoutePopDisposition.html)
    Indicates whether the current route should be popped. 
[ScrollbarOrientation](https://api.flutter.dev/flutter/widgets/ScrollbarOrientation.html)
    An orientation along either the horizontal or vertical [Axis](https://api.flutter.dev/flutter/painting/Axis.html). 
[ScrollDecelerationRate](https://api.flutter.dev/flutter/widgets/ScrollDecelerationRate.html)
    The rate at which scroll momentum will be decelerated. 
[ScrollIncrementType](https://api.flutter.dev/flutter/widgets/ScrollIncrementType.html)
    Describes the type of scroll increment that will be performed by a [ScrollAction](https://api.flutter.dev/flutter/widgets/ScrollAction-class.html) on a [Scrollable](https://api.flutter.dev/flutter/widgets/Scrollable-class.html). 
[ScrollPositionAlignmentPolicy](https://api.flutter.dev/flutter/widgets/ScrollPositionAlignmentPolicy.html)
    The policy to use when applying the alignment parameter of [ScrollPosition.ensureVisible](https://api.flutter.dev/flutter/widgets/ScrollPosition/ensureVisible.html). 
[ScrollViewKeyboardDismissBehavior](https://api.flutter.dev/flutter/widgets/ScrollViewKeyboardDismissBehavior.html)
    A representation of how a [ScrollView](https://api.flutter.dev/flutter/widgets/ScrollView-class.html) should dismiss the on-screen keyboard. 
[SelectionChangedCause](https://api.flutter.dev/flutter/services/SelectionChangedCause.html)
    Indicates what triggered the change in selected text (including changes to the cursor location). 
[SmartDashesType](https://api.flutter.dev/flutter/services/SmartDashesType.html)
    Indicates how to handle the intelligent replacement of dashes in text input. 
[SmartQuotesType](https://api.flutter.dev/flutter/services/SmartQuotesType.html)
    Indicates how to handle the intelligent replacement of quotes in text input. 
[SnapshotMode](https://api.flutter.dev/flutter/widgets/SnapshotMode.html)
    Controls how the [SnapshotWidget](https://api.flutter.dev/flutter/widgets/SnapshotWidget-class.html) paints its child. 
[StackFit](https://api.flutter.dev/flutter/rendering/StackFit.html)
    How to size the non-positioned children of a [Stack](https://api.flutter.dev/flutter/widgets/Stack-class.html). 
[StrokeCap](https://api.flutter.dev/flutter/dart-ui/StrokeCap.html)
    Styles to use for line endings. 
[StrokeJoin](https://api.flutter.dev/flutter/dart-ui/StrokeJoin.html)
    Styles to use for line segment joins. 
[TableCellVerticalAlignment](https://api.flutter.dev/flutter/rendering/TableCellVerticalAlignment.html)
    Vertical alignment options for cells in [RenderTable](https://api.flutter.dev/flutter/rendering/RenderTable-class.html) objects. 
[TargetPlatform](https://api.flutter.dev/flutter/foundation/TargetPlatform.html)
    The platform that user interaction should adapt to target. 
[TextAffinity](https://api.flutter.dev/flutter/dart-ui/TextAffinity.html)
    A way to disambiguate a [TextPosition](https://api.flutter.dev/flutter/dart-ui/TextPosition-class.html) when its offset could match two different locations in the rendered string. 
[TextAlign](https://api.flutter.dev/flutter/dart-ui/TextAlign.html)
    Whether and how to align text horizontally. 
[TextBaseline](https://api.flutter.dev/flutter/dart-ui/TextBaseline.html)
    A horizontal line used for aligning text. 
[TextDecorationStyle](https://api.flutter.dev/flutter/dart-ui/TextDecorationStyle.html)
    The style in which to draw a text decoration 
[TextDirection](https://api.flutter.dev/flutter/dart-ui/TextDirection.html)
    A direction in which text flows. 
[TextLeadingDistribution](https://api.flutter.dev/flutter/dart-ui/TextLeadingDistribution.html)
    How the ["leading"](https://en.wikipedia.org/wiki/Leading) is distributed over and under the text. 
[TextOverflow](https://api.flutter.dev/flutter/painting/TextOverflow.html)
    How overflowing text should be handled. 
[TextSelectionHandleType](https://api.flutter.dev/flutter/rendering/TextSelectionHandleType.html)
    The type of selection handle to be displayed. 
[TextWidthBasis](https://api.flutter.dev/flutter/painting/TextWidthBasis.html)
    The different ways of measuring the width of one or more lines of text. 
[TileMode](https://api.flutter.dev/flutter/dart-ui/TileMode.html)
    Defines what happens at the edge of a gradient or the sampling of a source image in an [ImageFilter](https://api.flutter.dev/flutter/dart-ui/ImageFilter-class.html). 
[TraversalDirection](https://api.flutter.dev/flutter/widgets/TraversalDirection.html)
    A direction along either the horizontal or vertical axes. 
[TraversalEdgeBehavior](https://api.flutter.dev/flutter/widgets/TraversalEdgeBehavior.html)
    Controls the transfer of focus beyond the first and the last items of a [FocusScopeNode](https://api.flutter.dev/flutter/widgets/FocusScopeNode-class.html). 
[UnfocusDisposition](https://api.flutter.dev/flutter/widgets/UnfocusDisposition.html)
    Describe what should happen after [FocusNode.unfocus](https://api.flutter.dev/flutter/widgets/FocusNode/unfocus.html) is called. 
[VertexMode](https://api.flutter.dev/flutter/dart-ui/VertexMode.html)
    Defines how a list of points is interpreted when drawing a set of triangles. 
[VerticalDirection](https://api.flutter.dev/flutter/painting/VerticalDirection.html)
    A direction in which boxes flow vertically. 
[WidgetInspectorServiceExtensions](https://api.flutter.dev/flutter/widgets/WidgetInspectorServiceExtensions.html)
    Service extension constants for the Widget Inspector. 
[WidgetsServiceExtensions](https://api.flutter.dev/flutter/widgets/WidgetsServiceExtensions.html)
    Service extension constants for the widgets library. 
[WrapAlignment](https://api.flutter.dev/flutter/rendering/WrapAlignment.html)
    How [Wrap](https://api.flutter.dev/flutter/widgets/Wrap-class.html) should align objects. 
[WrapCrossAlignment](https://api.flutter.dev/flutter/rendering/WrapCrossAlignment.html)
    Who [Wrap](https://api.flutter.dev/flutter/widgets/Wrap-class.html) should align children within a run in the cross axis. 

Typedefs

[ActionListenerCallback](https://api.flutter.dev/flutter/widgets/ActionListenerCallback.html) = void Function([Action](https://api.flutter.dev/flutter/widgets/Action-class.html)<[Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html)> action)
    The kind of callback that an [Action](https://api.flutter.dev/flutter/widgets/Action-class.html) uses to notify of changes to the action's state. 
[AnimatableCallback](https://api.flutter.dev/flutter/animation/AnimatableCallback.html)<T> = T Function([double](https://api.flutter.dev/flutter/dart-core/double-class.html))
    A typedef used by [Animatable.fromCallback](https://api.flutter.dev/flutter/animation/Animatable/Animatable.fromCallback.html) to create an [Animatable](https://api.flutter.dev/flutter/animation/Animatable-class.html) from a callback. 
[AnimatedCrossFadeBuilder](https://api.flutter.dev/flutter/widgets/AnimatedCrossFadeBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) topChild, [Key](https://api.flutter.dev/flutter/foundation/Key-class.html) topChildKey, [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) bottomChild, [Key](https://api.flutter.dev/flutter/foundation/Key-class.html) bottomChildKey)
    Signature for the [AnimatedCrossFade.layoutBuilder](https://api.flutter.dev/flutter/widgets/AnimatedCrossFade/layoutBuilder.html) callback. 
[AnimatedItemBuilder](https://api.flutter.dev/flutter/widgets/AnimatedItemBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [int](https://api.flutter.dev/flutter/dart-core/int-class.html) index, [Animation](https://api.flutter.dev/flutter/animation/Animation-class.html)<[double](https://api.flutter.dev/flutter/dart-core/double-class.html)> animation)
    Signature for the builder callback used by [AnimatedList](https://api.flutter.dev/flutter/widgets/AnimatedList-class.html) & [AnimatedGrid](https://api.flutter.dev/flutter/widgets/AnimatedGrid-class.html) to build their animated children. 
[AnimatedListItemBuilder](https://api.flutter.dev/flutter/widgets/AnimatedListItemBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [int](https://api.flutter.dev/flutter/dart-core/int-class.html) index, [Animation](https://api.flutter.dev/flutter/animation/Animation-class.html)<[double](https://api.flutter.dev/flutter/dart-core/double-class.html)> animation)
    Signature for the builder callback used by [AnimatedList](https://api.flutter.dev/flutter/widgets/AnimatedList-class.html). 
[AnimatedListRemovedItemBuilder](https://api.flutter.dev/flutter/widgets/AnimatedListRemovedItemBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [Animation](https://api.flutter.dev/flutter/animation/Animation-class.html)<[double](https://api.flutter.dev/flutter/dart-core/double-class.html)> animation)
    Signature for the builder callback used by [AnimatedListState.removeItem](https://api.flutter.dev/flutter/widgets/AnimatedListState/removeItem.html). 
[AnimatedRemovedItemBuilder](https://api.flutter.dev/flutter/widgets/AnimatedRemovedItemBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [Animation](https://api.flutter.dev/flutter/animation/Animation-class.html)<[double](https://api.flutter.dev/flutter/dart-core/double-class.html)> animation)
    Signature for the builder callback used in [AnimatedListState.removeItem](https://api.flutter.dev/flutter/widgets/AnimatedListState/removeItem.html) and [AnimatedGridState.removeItem](https://api.flutter.dev/flutter/widgets/AnimatedGridState/removeItem.html) to animate their children after they have been removed. 
[AnimatedSwitcherLayoutBuilder](https://api.flutter.dev/flutter/widgets/AnimatedSwitcherLayoutBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html)? currentChild, [List](https://api.flutter.dev/flutter/dart-core/List-class.html)<[Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html)> previousChildren)
    Signature for builders used to generate custom layouts for [AnimatedSwitcher](https://api.flutter.dev/flutter/widgets/AnimatedSwitcher-class.html). 
[AnimatedSwitcherTransitionBuilder](https://api.flutter.dev/flutter/widgets/AnimatedSwitcherTransitionBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) child, [Animation](https://api.flutter.dev/flutter/animation/Animation-class.html)<[double](https://api.flutter.dev/flutter/dart-core/double-class.html)> animation)
    Signature for builders used to generate custom transitions for [AnimatedSwitcher](https://api.flutter.dev/flutter/widgets/AnimatedSwitcher-class.html). 
[AnimatedTransitionBuilder](https://api.flutter.dev/flutter/widgets/AnimatedTransitionBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [Animation](https://api.flutter.dev/flutter/animation/Animation-class.html)<[double](https://api.flutter.dev/flutter/dart-core/double-class.html)> animation, [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html)? child)
    Builder callback used by [DualTransitionBuilder](https://api.flutter.dev/flutter/widgets/DualTransitionBuilder-class.html). 
[AnimationStatusListener](https://api.flutter.dev/flutter/animation/AnimationStatusListener.html) = void Function([AnimationStatus](https://api.flutter.dev/flutter/animation/AnimationStatus.html) status)
    Signature for listeners attached using [Animation.addStatusListener](https://api.flutter.dev/flutter/animation/Animation/addStatusListener.html). 
[AppPrivateCommandCallback](https://api.flutter.dev/flutter/widgets/AppPrivateCommandCallback.html) = void Function([String](https://api.flutter.dev/flutter/dart-core/String-class.html), [Map](https://api.flutter.dev/flutter/dart-core/Map-class.html)<[String](https://api.flutter.dev/flutter/dart-core/String-class.html), dynamic>)
    Signature for the callback that reports the app private command results. 
[AsyncWidgetBuilder](https://api.flutter.dev/flutter/widgets/AsyncWidgetBuilder.html)<T> = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [AsyncSnapshot](https://api.flutter.dev/flutter/widgets/AsyncSnapshot-class.html)<T> snapshot)
    Signature for strategies that build widgets based on asynchronous interaction. 
[AutocompleteFieldViewBuilder](https://api.flutter.dev/flutter/widgets/AutocompleteFieldViewBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [TextEditingController](https://api.flutter.dev/flutter/widgets/TextEditingController-class.html) textEditingController, [FocusNode](https://api.flutter.dev/flutter/widgets/FocusNode-class.html) focusNode, [VoidCallback](https://api.flutter.dev/flutter/dart-ui/VoidCallback.html) onFieldSubmitted)
    The type of the Autocomplete callback which returns the widget that contains the input [TextField](https://api.flutter.dev/flutter/material/TextField-class.html) or [TextFormField](https://api.flutter.dev/flutter/material/TextFormField-class.html). 
[AutocompleteOnSelected](https://api.flutter.dev/flutter/widgets/AutocompleteOnSelected.html)<T extends [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)> = void Function(T option)
    The type of the callback used by the [RawAutocomplete](https://api.flutter.dev/flutter/widgets/RawAutocomplete-class.html) widget to indicate that the user has selected an option. 
[AutocompleteOptionsBuilder](https://api.flutter.dev/flutter/widgets/AutocompleteOptionsBuilder.html)<T extends [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)> = [FutureOr](https://api.flutter.dev/flutter/dart-async/FutureOr-class.html)<[Iterable](https://api.flutter.dev/flutter/dart-core/Iterable-class.html)<T>> Function([TextEditingValue](https://api.flutter.dev/flutter/services/TextEditingValue-class.html) textEditingValue)
    The type of the [RawAutocomplete](https://api.flutter.dev/flutter/widgets/RawAutocomplete-class.html) callback which computes the list of optional completions for the widget's field, based on the text the user has entered so far. 
[AutocompleteOptionsViewBuilder](https://api.flutter.dev/flutter/widgets/AutocompleteOptionsViewBuilder.html)<T extends [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)> = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [AutocompleteOnSelected](https://api.flutter.dev/flutter/widgets/AutocompleteOnSelected.html)<T> onSelected, [Iterable](https://api.flutter.dev/flutter/dart-core/Iterable-class.html)<T> options)
    The type of the [RawAutocomplete](https://api.flutter.dev/flutter/widgets/RawAutocomplete-class.html) callback which returns a [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) that displays the specified options and calls onSelected if the user selects an option. 
[AutocompleteOptionToString](https://api.flutter.dev/flutter/widgets/AutocompleteOptionToString.html)<T extends [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)> = [String](https://api.flutter.dev/flutter/dart-core/String-class.html) Function(T option)
    The type of the [RawAutocomplete](https://api.flutter.dev/flutter/widgets/RawAutocomplete-class.html) callback that converts an option value to a string which can be displayed in the widget's options menu. 
[BoxConstraintsTransform](https://api.flutter.dev/flutter/rendering/BoxConstraintsTransform.html) = [BoxConstraints](https://api.flutter.dev/flutter/rendering/BoxConstraints-class.html) Function([BoxConstraints](https://api.flutter.dev/flutter/rendering/BoxConstraints-class.html))
    Signature for a function that transforms a [BoxConstraints](https://api.flutter.dev/flutter/rendering/BoxConstraints-class.html) to another [BoxConstraints](https://api.flutter.dev/flutter/rendering/BoxConstraints-class.html). 
[ChildIndexGetter](https://api.flutter.dev/flutter/widgets/ChildIndexGetter.html) = [int](https://api.flutter.dev/flutter/dart-core/int-class.html)? Function([Key](https://api.flutter.dev/flutter/foundation/Key-class.html) key)
    Called to find the new index of a child based on its key in case of reordering. 
[ConditionalElementVisitor](https://api.flutter.dev/flutter/widgets/ConditionalElementVisitor.html) = [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) Function([Element](https://api.flutter.dev/flutter/widgets/Element-class.html) element)
    Signature for the callback to [BuildContext.visitAncestorElements](https://api.flutter.dev/flutter/widgets/BuildContext/visitAncestorElements.html). 
[ConfirmDismissCallback](https://api.flutter.dev/flutter/widgets/ConfirmDismissCallback.html) = [Future](https://api.flutter.dev/flutter/dart-async/Future-class.html)<[bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)?> Function([DismissDirection](https://api.flutter.dev/flutter/widgets/DismissDirection.html) direction)
    Signature used by [Dismissible](https://api.flutter.dev/flutter/widgets/Dismissible-class.html) to give the application an opportunity to confirm or veto a dismiss gesture. 
[CreatePlatformViewCallback](https://api.flutter.dev/flutter/widgets/CreatePlatformViewCallback.html) = [PlatformViewController](https://api.flutter.dev/flutter/services/PlatformViewController-class.html) Function([PlatformViewCreationParams](https://api.flutter.dev/flutter/widgets/PlatformViewCreationParams-class.html) params)
    Constructs a [PlatformViewController](https://api.flutter.dev/flutter/services/PlatformViewController-class.html). 
[CreateRectTween](https://api.flutter.dev/flutter/widgets/CreateRectTween.html) = [Tween](https://api.flutter.dev/flutter/animation/Tween-class.html)<[Rect](https://api.flutter.dev/flutter/dart-ui/Rect-class.html)?> Function([Rect](https://api.flutter.dev/flutter/dart-ui/Rect-class.html)? begin, [Rect](https://api.flutter.dev/flutter/dart-ui/Rect-class.html)? end)
    Signature for a function that takes two [Rect](https://api.flutter.dev/flutter/dart-ui/Rect-class.html) instances and returns a [RectTween](https://api.flutter.dev/flutter/animation/RectTween-class.html) that transitions between them. 
[DecoderBufferCallback](https://api.flutter.dev/flutter/painting/DecoderBufferCallback.html) = [Future](https://api.flutter.dev/flutter/dart-async/Future-class.html)<[Codec](https://api.flutter.dev/flutter/dart-ui/Codec-class.html)> Function([ImmutableBuffer](https://api.flutter.dev/flutter/dart-ui/ImmutableBuffer-class.html) buffer, {[bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) allowUpscaling, [int](https://api.flutter.dev/flutter/dart-core/int-class.html)? cacheHeight, [int](https://api.flutter.dev/flutter/dart-core/int-class.html)? cacheWidth})
    Performs the decode process for use in [ImageProvider.loadBuffer](https://api.flutter.dev/flutter/painting/ImageProvider/loadBuffer.html). 
[DecoderCallback](https://api.flutter.dev/flutter/painting/DecoderCallback.html) = [Future](https://api.flutter.dev/flutter/dart-async/Future-class.html)<[Codec](https://api.flutter.dev/flutter/dart-ui/Codec-class.html)> Function([Uint8List](https://api.flutter.dev/flutter/dart-typed_data/Uint8List-class.html) buffer, {[bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) allowUpscaling, [int](https://api.flutter.dev/flutter/dart-core/int-class.html)? cacheHeight, [int](https://api.flutter.dev/flutter/dart-core/int-class.html)? cacheWidth})
    Performs the decode process for use in [ImageProvider.load](https://api.flutter.dev/flutter/painting/ImageProvider/load.html). 
[DismissDirectionCallback](https://api.flutter.dev/flutter/widgets/DismissDirectionCallback.html) = void Function([DismissDirection](https://api.flutter.dev/flutter/widgets/DismissDirection.html) direction)
    Signature used by [Dismissible](https://api.flutter.dev/flutter/widgets/Dismissible-class.html) to indicate that it has been dismissed in the given direction. 
[DismissUpdateCallback](https://api.flutter.dev/flutter/widgets/DismissUpdateCallback.html) = void Function([DismissUpdateDetails](https://api.flutter.dev/flutter/widgets/DismissUpdateDetails-class.html) details)
    Signature used by [Dismissible](https://api.flutter.dev/flutter/widgets/Dismissible-class.html) to indicate that the dismissible has been dragged. 
[DragAnchorStrategy](https://api.flutter.dev/flutter/widgets/DragAnchorStrategy.html) = [Offset](https://api.flutter.dev/flutter/dart-ui/Offset-class.html) Function([Draggable](https://api.flutter.dev/flutter/widgets/Draggable-class.html)<[Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)> draggable, [BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [Offset](https://api.flutter.dev/flutter/dart-ui/Offset-class.html) position)
    Signature for the strategy that determines the drag start point of a [Draggable](https://api.flutter.dev/flutter/widgets/Draggable-class.html). 
[DragEndCallback](https://api.flutter.dev/flutter/widgets/DragEndCallback.html) = void Function([DraggableDetails](https://api.flutter.dev/flutter/widgets/DraggableDetails-class.html) details)
    Signature for when the draggable is dropped. 
[DraggableCanceledCallback](https://api.flutter.dev/flutter/widgets/DraggableCanceledCallback.html) = void Function([Velocity](https://api.flutter.dev/flutter/gestures/Velocity-class.html) velocity, [Offset](https://api.flutter.dev/flutter/dart-ui/Offset-class.html) offset)
    Signature for when a [Draggable](https://api.flutter.dev/flutter/widgets/Draggable-class.html) is dropped without being accepted by a [DragTarget](https://api.flutter.dev/flutter/widgets/DragTarget-class.html). 
[DragTargetAccept](https://api.flutter.dev/flutter/widgets/DragTargetAccept.html)<T> = void Function(T data)
    Signature for causing a [DragTarget](https://api.flutter.dev/flutter/widgets/DragTarget-class.html) to accept the given data. 
[DragTargetAcceptWithDetails](https://api.flutter.dev/flutter/widgets/DragTargetAcceptWithDetails.html)<T> = void Function([DragTargetDetails](https://api.flutter.dev/flutter/widgets/DragTargetDetails-class.html)<T> details)
    Signature for determining information about the acceptance by a [DragTarget](https://api.flutter.dev/flutter/widgets/DragTarget-class.html). 
[DragTargetBuilder](https://api.flutter.dev/flutter/widgets/DragTargetBuilder.html)<T> = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [List](https://api.flutter.dev/flutter/dart-core/List-class.html)<T?> candidateData, [List](https://api.flutter.dev/flutter/dart-core/List-class.html) rejectedData)
    Signature for building children of a [DragTarget](https://api.flutter.dev/flutter/widgets/DragTarget-class.html). 
[DragTargetLeave](https://api.flutter.dev/flutter/widgets/DragTargetLeave.html)<T> = void Function(T? data)
    Signature for when a [Draggable](https://api.flutter.dev/flutter/widgets/Draggable-class.html) leaves a [DragTarget](https://api.flutter.dev/flutter/widgets/DragTarget-class.html). 
[DragTargetMove](https://api.flutter.dev/flutter/widgets/DragTargetMove.html)<T> = void Function([DragTargetDetails](https://api.flutter.dev/flutter/widgets/DragTargetDetails-class.html)<T> details)
    Signature for when a [Draggable](https://api.flutter.dev/flutter/widgets/Draggable-class.html) moves within a [DragTarget](https://api.flutter.dev/flutter/widgets/DragTarget-class.html). 
[DragTargetWillAccept](https://api.flutter.dev/flutter/widgets/DragTargetWillAccept.html)<T> = [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) Function(T? data)
    Signature for determining whether the given data will be accepted by a [DragTarget](https://api.flutter.dev/flutter/widgets/DragTarget-class.html). 
[DragUpdateCallback](https://api.flutter.dev/flutter/widgets/DragUpdateCallback.html) = void Function([DragUpdateDetails](https://api.flutter.dev/flutter/gestures/DragUpdateDetails-class.html) details)
    Signature for when a [Draggable](https://api.flutter.dev/flutter/widgets/Draggable-class.html) is dragged across the screen. 
[EditableTextContextMenuBuilder](https://api.flutter.dev/flutter/widgets/EditableTextContextMenuBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [EditableTextState](https://api.flutter.dev/flutter/widgets/EditableTextState-class.html) editableTextState)
    Signature for a widget builder that builds a context menu for the given [EditableTextState](https://api.flutter.dev/flutter/widgets/EditableTextState-class.html). 
[ElementVisitor](https://api.flutter.dev/flutter/widgets/ElementVisitor.html) = void Function([Element](https://api.flutter.dev/flutter/widgets/Element-class.html) element)
    Signature for the callback to [BuildContext.visitChildElements](https://api.flutter.dev/flutter/widgets/BuildContext/visitChildElements.html). 
[ErrorWidgetBuilder](https://api.flutter.dev/flutter/widgets/ErrorWidgetBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([FlutterErrorDetails](https://api.flutter.dev/flutter/foundation/FlutterErrorDetails-class.html) details)
    Signature for the constructor that is called when an error occurs while building a widget. 
[FocusOnKeyCallback](https://api.flutter.dev/flutter/widgets/FocusOnKeyCallback.html) = [KeyEventResult](https://api.flutter.dev/flutter/widgets/KeyEventResult.html) Function([FocusNode](https://api.flutter.dev/flutter/widgets/FocusNode-class.html) node, [RawKeyEvent](https://api.flutter.dev/flutter/services/RawKeyEvent-class.html) event)
    Signature of a callback used by [Focus.onKey](https://api.flutter.dev/flutter/widgets/Focus/onKey.html) and [FocusScope.onKey](https://api.flutter.dev/flutter/widgets/Focus/onKey.html) to receive key events. 
[FocusOnKeyEventCallback](https://api.flutter.dev/flutter/widgets/FocusOnKeyEventCallback.html) = [KeyEventResult](https://api.flutter.dev/flutter/widgets/KeyEventResult.html) Function([FocusNode](https://api.flutter.dev/flutter/widgets/FocusNode-class.html) node, [KeyEvent](https://api.flutter.dev/flutter/services/KeyEvent-class.html) event)
    Signature of a callback used by [Focus.onKeyEvent](https://api.flutter.dev/flutter/widgets/Focus/onKeyEvent.html) and [FocusScope.onKeyEvent](https://api.flutter.dev/flutter/widgets/Focus/onKeyEvent.html) to receive key events. 
[FormFieldBuilder](https://api.flutter.dev/flutter/widgets/FormFieldBuilder.html)<T> = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([FormFieldState](https://api.flutter.dev/flutter/widgets/FormFieldState-class.html)<T> field)
    Signature for building the widget representing the form field. 
[FormFieldSetter](https://api.flutter.dev/flutter/widgets/FormFieldSetter.html)<T> = void Function(T? newValue)
    Signature for being notified when a form field changes value. 
[FormFieldValidator](https://api.flutter.dev/flutter/widgets/FormFieldValidator.html)<T> = [String](https://api.flutter.dev/flutter/dart-core/String-class.html)? Function(T? value)
    Signature for validating a form field. 
[GenerateAppTitle](https://api.flutter.dev/flutter/widgets/GenerateAppTitle.html) = [String](https://api.flutter.dev/flutter/dart-core/String-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context)
    The signature of [WidgetsApp.onGenerateTitle](https://api.flutter.dev/flutter/widgets/WidgetsApp/onGenerateTitle.html). 
[GestureCancelCallback](https://api.flutter.dev/flutter/widgets/GestureCancelCallback.html) = void Function()
    Signature for when the pointer that previously triggered a [GestureTapDragDownCallback](https://api.flutter.dev/flutter/widgets/GestureTapDragDownCallback.html) did not complete. 
[GestureDragCancelCallback](https://api.flutter.dev/flutter/gestures/GestureDragCancelCallback.html) = void Function()
    Signature for when the pointer that previously triggered a [GestureDragDownCallback](https://api.flutter.dev/flutter/gestures/GestureDragDownCallback.html) did not complete. 
[GestureDragDownCallback](https://api.flutter.dev/flutter/gestures/GestureDragDownCallback.html) = void Function([DragDownDetails](https://api.flutter.dev/flutter/gestures/DragDownDetails-class.html) details)
    Signature for when a pointer has contacted the screen and might begin to move. 
[GestureDragEndCallback](https://api.flutter.dev/flutter/gestures/GestureDragEndCallback.html) = void Function([DragEndDetails](https://api.flutter.dev/flutter/gestures/DragEndDetails-class.html) details)
    Signature for when a pointer that was previously in contact with the screen and moving is no longer in contact with the screen. 
[GestureDragStartCallback](https://api.flutter.dev/flutter/gestures/GestureDragStartCallback.html) = void Function([DragStartDetails](https://api.flutter.dev/flutter/gestures/DragStartDetails-class.html) details)
    Signature for when a pointer has contacted the screen and has begun to move. 
[GestureDragUpdateCallback](https://api.flutter.dev/flutter/gestures/GestureDragUpdateCallback.html) = void Function([DragUpdateDetails](https://api.flutter.dev/flutter/gestures/DragUpdateDetails-class.html) details)
    Signature for when a pointer that is in contact with the screen and moving has moved again. 
[GestureForcePressEndCallback](https://api.flutter.dev/flutter/gestures/GestureForcePressEndCallback.html) = void Function([ForcePressDetails](https://api.flutter.dev/flutter/gestures/ForcePressDetails-class.html) details)
    Signature for when the pointer that previously triggered a [ForcePressGestureRecognizer.onStart](https://api.flutter.dev/flutter/gestures/ForcePressGestureRecognizer/onStart.html) callback is no longer in contact with the screen. 
[GestureForcePressPeakCallback](https://api.flutter.dev/flutter/gestures/GestureForcePressPeakCallback.html) = void Function([ForcePressDetails](https://api.flutter.dev/flutter/gestures/ForcePressDetails-class.html) details)
    Signature used by [ForcePressGestureRecognizer](https://api.flutter.dev/flutter/gestures/ForcePressGestureRecognizer-class.html) for when a pointer that has pressed with at least [ForcePressGestureRecognizer.peakPressure](https://api.flutter.dev/flutter/gestures/ForcePressGestureRecognizer/peakPressure.html). 
[GestureForcePressStartCallback](https://api.flutter.dev/flutter/gestures/GestureForcePressStartCallback.html) = void Function([ForcePressDetails](https://api.flutter.dev/flutter/gestures/ForcePressDetails-class.html) details)
    Signature used by a [ForcePressGestureRecognizer](https://api.flutter.dev/flutter/gestures/ForcePressGestureRecognizer-class.html) for when a pointer has pressed with at least [ForcePressGestureRecognizer.startPressure](https://api.flutter.dev/flutter/gestures/ForcePressGestureRecognizer/startPressure.html). 
[GestureForcePressUpdateCallback](https://api.flutter.dev/flutter/gestures/GestureForcePressUpdateCallback.html) = void Function([ForcePressDetails](https://api.flutter.dev/flutter/gestures/ForcePressDetails-class.html) details)
    Signature used by [ForcePressGestureRecognizer](https://api.flutter.dev/flutter/gestures/ForcePressGestureRecognizer-class.html) during the frames after the triggering of a [ForcePressGestureRecognizer.onStart](https://api.flutter.dev/flutter/gestures/ForcePressGestureRecognizer/onStart.html) callback. 
[GestureLongPressCallback](https://api.flutter.dev/flutter/gestures/GestureLongPressCallback.html) = void Function()
    Callback signature for [LongPressGestureRecognizer.onLongPress](https://api.flutter.dev/flutter/gestures/LongPressGestureRecognizer/onLongPress.html). 
[GestureLongPressEndCallback](https://api.flutter.dev/flutter/gestures/GestureLongPressEndCallback.html) = void Function([LongPressEndDetails](https://api.flutter.dev/flutter/gestures/LongPressEndDetails-class.html) details)
    Callback signature for [LongPressGestureRecognizer.onLongPressEnd](https://api.flutter.dev/flutter/gestures/LongPressGestureRecognizer/onLongPressEnd.html). 
[GestureLongPressMoveUpdateCallback](https://api.flutter.dev/flutter/gestures/GestureLongPressMoveUpdateCallback.html) = void Function([LongPressMoveUpdateDetails](https://api.flutter.dev/flutter/gestures/LongPressMoveUpdateDetails-class.html) details)
    Callback signature for [LongPressGestureRecognizer.onLongPressMoveUpdate](https://api.flutter.dev/flutter/gestures/LongPressGestureRecognizer/onLongPressMoveUpdate.html). 
[GestureLongPressStartCallback](https://api.flutter.dev/flutter/gestures/GestureLongPressStartCallback.html) = void Function([LongPressStartDetails](https://api.flutter.dev/flutter/gestures/LongPressStartDetails-class.html) details)
    Callback signature for [LongPressGestureRecognizer.onLongPressStart](https://api.flutter.dev/flutter/gestures/LongPressGestureRecognizer/onLongPressStart.html). 
[GestureLongPressUpCallback](https://api.flutter.dev/flutter/gestures/GestureLongPressUpCallback.html) = void Function()
    Callback signature for [LongPressGestureRecognizer.onLongPressUp](https://api.flutter.dev/flutter/gestures/LongPressGestureRecognizer/onLongPressUp.html). 
[GestureRecognizerFactoryConstructor](https://api.flutter.dev/flutter/widgets/GestureRecognizerFactoryConstructor.html)<T extends [GestureRecognizer](https://api.flutter.dev/flutter/gestures/GestureRecognizer-class.html)> = T Function()
    Signature for closures that implement [GestureRecognizerFactory.constructor](https://api.flutter.dev/flutter/widgets/GestureRecognizerFactory/constructor.html). 
[GestureRecognizerFactoryInitializer](https://api.flutter.dev/flutter/widgets/GestureRecognizerFactoryInitializer.html)<T extends [GestureRecognizer](https://api.flutter.dev/flutter/gestures/GestureRecognizer-class.html)> = void Function(T instance)
    Signature for closures that implement [GestureRecognizerFactory.initializer](https://api.flutter.dev/flutter/widgets/GestureRecognizerFactory/initializer.html). 
[GestureScaleEndCallback](https://api.flutter.dev/flutter/gestures/GestureScaleEndCallback.html) = void Function([ScaleEndDetails](https://api.flutter.dev/flutter/gestures/ScaleEndDetails-class.html) details)
    Signature for when the pointers are no longer in contact with the screen. 
[GestureScaleStartCallback](https://api.flutter.dev/flutter/gestures/GestureScaleStartCallback.html) = void Function([ScaleStartDetails](https://api.flutter.dev/flutter/gestures/ScaleStartDetails-class.html) details)
    Signature for when the pointers in contact with the screen have established a focal point and initial scale of 1.0. 
[GestureScaleUpdateCallback](https://api.flutter.dev/flutter/gestures/GestureScaleUpdateCallback.html) = void Function([ScaleUpdateDetails](https://api.flutter.dev/flutter/gestures/ScaleUpdateDetails-class.html) details)
    Signature for when the pointers in contact with the screen have indicated a new focal point and/or scale. 
[GestureTapCallback](https://api.flutter.dev/flutter/gestures/GestureTapCallback.html) = void Function()
    Signature for when a tap has occurred. 
[GestureTapCancelCallback](https://api.flutter.dev/flutter/gestures/GestureTapCancelCallback.html) = void Function()
    Signature for when the pointer that previously triggered a [GestureTapDownCallback](https://api.flutter.dev/flutter/gestures/GestureTapDownCallback.html) will not end up causing a tap. 
[GestureTapDownCallback](https://api.flutter.dev/flutter/gestures/GestureTapDownCallback.html) = void Function([TapDownDetails](https://api.flutter.dev/flutter/gestures/TapDownDetails-class.html) details)
    Signature for when a pointer that might cause a tap has contacted the screen. 
[GestureTapDragDownCallback](https://api.flutter.dev/flutter/widgets/GestureTapDragDownCallback.html) = void Function([TapDragDownDetails](https://api.flutter.dev/flutter/widgets/TapDragDownDetails-class.html) details)
    Signature for when a pointer that might cause a tap has contacted the screen. 
[GestureTapDragEndCallback](https://api.flutter.dev/flutter/widgets/GestureTapDragEndCallback.html) = void Function([TapDragEndDetails](https://api.flutter.dev/flutter/widgets/TapDragEndDetails-class.html) endDetails)
    Signature for when a pointer that was previously in contact with the screen and moving is no longer in contact with the screen. 
[GestureTapDragStartCallback](https://api.flutter.dev/flutter/widgets/GestureTapDragStartCallback.html) = void Function([TapDragStartDetails](https://api.flutter.dev/flutter/widgets/TapDragStartDetails-class.html) details)
    Signature for when a pointer has contacted the screen and has begun to move. 
[GestureTapDragUpCallback](https://api.flutter.dev/flutter/widgets/GestureTapDragUpCallback.html) = void Function([TapDragUpDetails](https://api.flutter.dev/flutter/widgets/TapDragUpDetails-class.html) details)
    Signature for when a pointer that will trigger a tap has stopped contacting the screen. 
[GestureTapDragUpdateCallback](https://api.flutter.dev/flutter/widgets/GestureTapDragUpdateCallback.html) = void Function([TapDragUpdateDetails](https://api.flutter.dev/flutter/widgets/TapDragUpdateDetails-class.html) details)
    Signature for when a pointer that is in contact with the screen and moving has moved again. 
[GestureTapUpCallback](https://api.flutter.dev/flutter/gestures/GestureTapUpCallback.html) = void Function([TapUpDetails](https://api.flutter.dev/flutter/gestures/TapUpDetails-class.html) details)
    Signature for when a pointer that will trigger a tap has stopped contacting the screen. 
[HeroFlightShuttleBuilder](https://api.flutter.dev/flutter/widgets/HeroFlightShuttleBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) flightContext, [Animation](https://api.flutter.dev/flutter/animation/Animation-class.html)<[double](https://api.flutter.dev/flutter/dart-core/double-class.html)> animation, [HeroFlightDirection](https://api.flutter.dev/flutter/widgets/HeroFlightDirection.html) flightDirection, [BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) fromHeroContext, [BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) toHeroContext)
    A function that lets [Hero](https://api.flutter.dev/flutter/widgets/Hero-class.html)es self supply a [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) that is shown during the hero's flight from one route to another instead of default (which is to show the destination route's instance of the Hero). 
[HeroPlaceholderBuilder](https://api.flutter.dev/flutter/widgets/HeroPlaceholderBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [Size](https://api.flutter.dev/flutter/dart-ui/Size-class.html) heroSize, [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) child)
    Signature for a function that builds a [Hero](https://api.flutter.dev/flutter/widgets/Hero-class.html) placeholder widget given a child and a [Size](https://api.flutter.dev/flutter/dart-ui/Size-class.html). 
[HttpClientProvider](https://api.flutter.dev/flutter/painting/HttpClientProvider.html) = [HttpClient](https://api.flutter.dev/flutter/dart-io/HttpClient-class.html) Function()
    Signature for a method that returns an [HttpClient](https://api.flutter.dev/flutter/dart-io/HttpClient-class.html). 
[ImageChunkListener](https://api.flutter.dev/flutter/painting/ImageChunkListener.html) = void Function([ImageChunkEvent](https://api.flutter.dev/flutter/painting/ImageChunkEvent-class.html) event)
    Signature for listening to [ImageChunkEvent](https://api.flutter.dev/flutter/painting/ImageChunkEvent-class.html) events. 
[ImageDecoderCallback](https://api.flutter.dev/flutter/painting/ImageDecoderCallback.html) = [Future](https://api.flutter.dev/flutter/dart-async/Future-class.html)<[Codec](https://api.flutter.dev/flutter/dart-ui/Codec-class.html)> Function([ImmutableBuffer](https://api.flutter.dev/flutter/dart-ui/ImmutableBuffer-class.html) buffer, {[TargetImageSizeCallback](https://api.flutter.dev/flutter/dart-ui/TargetImageSizeCallback.html)? getTargetSize})
    Performs the decode process for use in [ImageProvider.loadImage](https://api.flutter.dev/flutter/painting/ImageProvider/loadImage.html). 
[ImageErrorListener](https://api.flutter.dev/flutter/painting/ImageErrorListener.html) = void Function([Object](https://api.flutter.dev/flutter/dart-core/Object-class.html) exception, [StackTrace](https://api.flutter.dev/flutter/dart-core/StackTrace-class.html)? stackTrace)
    Signature for reporting errors when resolving images. 
[ImageErrorWidgetBuilder](https://api.flutter.dev/flutter/widgets/ImageErrorWidgetBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html) error, [StackTrace](https://api.flutter.dev/flutter/dart-core/StackTrace-class.html)? stackTrace)
    Signature used by [Image.errorBuilder](https://api.flutter.dev/flutter/widgets/Image/errorBuilder.html) to create a replacement widget to render instead of the image. 
[ImageFrameBuilder](https://api.flutter.dev/flutter/widgets/ImageFrameBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) child, [int](https://api.flutter.dev/flutter/dart-core/int-class.html)? frame, [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) wasSynchronouslyLoaded)
    Signature used by [Image.frameBuilder](https://api.flutter.dev/flutter/widgets/Image/frameBuilder.html) to control the widget that will be used when an [Image](https://api.flutter.dev/flutter/widgets/Image-class.html) is built. 
[ImageListener](https://api.flutter.dev/flutter/painting/ImageListener.html) = void Function([ImageInfo](https://api.flutter.dev/flutter/painting/ImageInfo-class.html) image, [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) synchronousCall)
    Signature for callbacks reporting that an image is available. 
[ImageLoadingBuilder](https://api.flutter.dev/flutter/widgets/ImageLoadingBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) child, [ImageChunkEvent](https://api.flutter.dev/flutter/painting/ImageChunkEvent-class.html)? loadingProgress)
    Signature used by [Image.loadingBuilder](https://api.flutter.dev/flutter/widgets/Image/loadingBuilder.html) to build a representation of the image's loading progress. 
[IndexedWidgetBuilder](https://api.flutter.dev/flutter/widgets/IndexedWidgetBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [int](https://api.flutter.dev/flutter/dart-core/int-class.html) index)
    Signature for a function that creates a widget for a given index, e.g., in a list. 
[InitialRouteListFactory](https://api.flutter.dev/flutter/widgets/InitialRouteListFactory.html) = [List](https://api.flutter.dev/flutter/dart-core/List-class.html)<[Route](https://api.flutter.dev/flutter/widgets/Route-class.html)> Function([String](https://api.flutter.dev/flutter/dart-core/String-class.html) initialRoute)
    The signature of [WidgetsApp.onGenerateInitialRoutes](https://api.flutter.dev/flutter/widgets/WidgetsApp/onGenerateInitialRoutes.html). 
[InlineSpanVisitor](https://api.flutter.dev/flutter/painting/InlineSpanVisitor.html) = [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) Function([InlineSpan](https://api.flutter.dev/flutter/painting/InlineSpan-class.html) span)
    Called on each span as [InlineSpan.visitChildren](https://api.flutter.dev/flutter/painting/InlineSpan/visitChildren.html) walks the [InlineSpan](https://api.flutter.dev/flutter/painting/InlineSpan-class.html) tree. 
[InspectorSelectButtonBuilder](https://api.flutter.dev/flutter/widgets/InspectorSelectButtonBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [VoidCallback](https://api.flutter.dev/flutter/dart-ui/VoidCallback.html) onPressed)
    Signature for the builder callback used by [WidgetInspector.selectButtonBuilder](https://api.flutter.dev/flutter/widgets/WidgetInspector/selectButtonBuilder.html). 
[InspectorSelectionChangedCallback](https://api.flutter.dev/flutter/widgets/InspectorSelectionChangedCallback.html) = void Function()
    Signature for the selection change callback used by [WidgetInspectorService.selectionChangedCallback](https://api.flutter.dev/flutter/widgets/WidgetInspectorService/selectionChangedCallback.html). 
[InteractiveViewerWidgetBuilder](https://api.flutter.dev/flutter/widgets/InteractiveViewerWidgetBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [Quad](https://api.flutter.dev/flutter/vector_math_64/Quad-class.html) viewport)
    A signature for widget builders that take a [Quad](https://api.flutter.dev/flutter/vector_math_64/Quad-class.html) of the current viewport. 
[LayoutWidgetBuilder](https://api.flutter.dev/flutter/widgets/LayoutWidgetBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [BoxConstraints](https://api.flutter.dev/flutter/rendering/BoxConstraints-class.html) constraints)
    The signature of the [LayoutBuilder](https://api.flutter.dev/flutter/widgets/LayoutBuilder-class.html) builder function. 
[LocaleListResolutionCallback](https://api.flutter.dev/flutter/widgets/LocaleListResolutionCallback.html) = [Locale](https://api.flutter.dev/flutter/dart-ui/Locale-class.html)? Function([List](https://api.flutter.dev/flutter/dart-core/List-class.html)<[Locale](https://api.flutter.dev/flutter/dart-ui/Locale-class.html)>? locales, [Iterable](https://api.flutter.dev/flutter/dart-core/Iterable-class.html)<[Locale](https://api.flutter.dev/flutter/dart-ui/Locale-class.html)> supportedLocales)
    The signature of [WidgetsApp.localeListResolutionCallback](https://api.flutter.dev/flutter/widgets/WidgetsApp/localeListResolutionCallback.html). 
[LocaleResolutionCallback](https://api.flutter.dev/flutter/widgets/LocaleResolutionCallback.html) = [Locale](https://api.flutter.dev/flutter/dart-ui/Locale-class.html)? Function([Locale](https://api.flutter.dev/flutter/dart-ui/Locale-class.html)? locale, [Iterable](https://api.flutter.dev/flutter/dart-core/Iterable-class.html)<[Locale](https://api.flutter.dev/flutter/dart-ui/Locale-class.html)> supportedLocales)
    The signature of [WidgetsApp.localeResolutionCallback](https://api.flutter.dev/flutter/widgets/WidgetsApp/localeResolutionCallback.html). 
[MagnifierBuilder](https://api.flutter.dev/flutter/widgets/MagnifierBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html)? Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [MagnifierController](https://api.flutter.dev/flutter/widgets/MagnifierController-class.html) controller, [ValueNotifier](https://api.flutter.dev/flutter/foundation/ValueNotifier-class.html)<[MagnifierInfo](https://api.flutter.dev/flutter/widgets/MagnifierInfo-class.html)> magnifierInfo)
    Signature for a builder that builds a [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) with a [MagnifierController](https://api.flutter.dev/flutter/widgets/MagnifierController-class.html). 
[MenuItemSerializableIdGenerator](https://api.flutter.dev/flutter/widgets/MenuItemSerializableIdGenerator.html) = [int](https://api.flutter.dev/flutter/dart-core/int-class.html) Function([PlatformMenuItem](https://api.flutter.dev/flutter/widgets/PlatformMenuItem-class.html) item)
    The signature for a function that generates unique menu item IDs for serialization of a [PlatformMenuItem](https://api.flutter.dev/flutter/widgets/PlatformMenuItem-class.html). 
[NavigatorFinderCallback](https://api.flutter.dev/flutter/widgets/NavigatorFinderCallback.html) = [NavigatorState](https://api.flutter.dev/flutter/widgets/NavigatorState-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context)
    A callback that given a [BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) finds a [NavigatorState](https://api.flutter.dev/flutter/widgets/NavigatorState-class.html). 
[NestedScrollViewHeaderSliversBuilder](https://api.flutter.dev/flutter/widgets/NestedScrollViewHeaderSliversBuilder.html) = [List](https://api.flutter.dev/flutter/dart-core/List-class.html)<[Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html)> Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) innerBoxIsScrolled)
    Signature used by [NestedScrollView](https://api.flutter.dev/flutter/widgets/NestedScrollView-class.html) for building its header. 
[NotificationListenerCallback](https://api.flutter.dev/flutter/widgets/NotificationListenerCallback.html)<T extends [Notification](https://api.flutter.dev/flutter/widgets/Notification-class.html)> = [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) Function(T notification)
    Signature for [Notification](https://api.flutter.dev/flutter/widgets/Notification-class.html) listeners. 
[NullableIndexedWidgetBuilder](https://api.flutter.dev/flutter/widgets/NullableIndexedWidgetBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html)? Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [int](https://api.flutter.dev/flutter/dart-core/int-class.html) index)
    Signature for a function that creates a widget for a given index, e.g., in a list, but may return null. 
[OnInvokeCallback](https://api.flutter.dev/flutter/widgets/OnInvokeCallback.html)<T extends [Intent](https://api.flutter.dev/flutter/widgets/Intent-class.html)> = [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? Function(T intent)
    The signature of a callback accepted by [CallbackAction.onInvoke](https://api.flutter.dev/flutter/widgets/CallbackAction/onInvoke.html). 
[OrientationWidgetBuilder](https://api.flutter.dev/flutter/widgets/OrientationWidgetBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [Orientation](https://api.flutter.dev/flutter/widgets/Orientation.html) orientation)
    Signature for a function that builds a widget given an [Orientation](https://api.flutter.dev/flutter/widgets/Orientation.html). 
[PageRouteFactory](https://api.flutter.dev/flutter/widgets/PageRouteFactory.html) = [PageRoute](https://api.flutter.dev/flutter/widgets/PageRoute-class.html)<T> Function<T>([RouteSettings](https://api.flutter.dev/flutter/widgets/RouteSettings-class.html) settings, [WidgetBuilder](https://api.flutter.dev/flutter/widgets/WidgetBuilder.html) builder)
    The signature of [WidgetsApp.pageRouteBuilder](https://api.flutter.dev/flutter/widgets/WidgetsApp/pageRouteBuilder.html). 
[PaintImageCallback](https://api.flutter.dev/flutter/painting/PaintImageCallback.html) = void Function([ImageSizeInfo](https://api.flutter.dev/flutter/painting/ImageSizeInfo-class.html))
    Called when the framework is about to paint an [Image](https://api.flutter.dev/flutter/dart-ui/Image-class.html) to a [Canvas](https://api.flutter.dev/flutter/dart-ui/Canvas-class.html) with an [ImageSizeInfo](https://api.flutter.dev/flutter/painting/ImageSizeInfo-class.html) that contains the decoded size of the image as well as its output size. 
[PlatformViewSurfaceFactory](https://api.flutter.dev/flutter/widgets/PlatformViewSurfaceFactory.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [PlatformViewController](https://api.flutter.dev/flutter/services/PlatformViewController-class.html) controller)
    A factory for a surface presenting a platform view as part of the widget hierarchy. 
[PointerCancelEventListener](https://api.flutter.dev/flutter/rendering/PointerCancelEventListener.html) = void Function([PointerCancelEvent](https://api.flutter.dev/flutter/gestures/PointerCancelEvent-class.html) event)
    Signature for listening to [PointerCancelEvent](https://api.flutter.dev/flutter/gestures/PointerCancelEvent-class.html) events. 
[PointerDownEventListener](https://api.flutter.dev/flutter/rendering/PointerDownEventListener.html) = void Function([PointerDownEvent](https://api.flutter.dev/flutter/gestures/PointerDownEvent-class.html) event)
    Signature for listening to [PointerDownEvent](https://api.flutter.dev/flutter/gestures/PointerDownEvent-class.html) events. 
[PointerMoveEventListener](https://api.flutter.dev/flutter/rendering/PointerMoveEventListener.html) = void Function([PointerMoveEvent](https://api.flutter.dev/flutter/gestures/PointerMoveEvent-class.html) event)
    Signature for listening to [PointerMoveEvent](https://api.flutter.dev/flutter/gestures/PointerMoveEvent-class.html) events. 
[PointerUpEventListener](https://api.flutter.dev/flutter/rendering/PointerUpEventListener.html) = void Function([PointerUpEvent](https://api.flutter.dev/flutter/gestures/PointerUpEvent-class.html) event)
    Signature for listening to [PointerUpEvent](https://api.flutter.dev/flutter/gestures/PointerUpEvent-class.html) events. 
[PopPageCallback](https://api.flutter.dev/flutter/widgets/PopPageCallback.html) = [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) Function([Route](https://api.flutter.dev/flutter/widgets/Route-class.html) route, dynamic result)
    Signature for the [Navigator.onPopPage](https://api.flutter.dev/flutter/widgets/Navigator/onPopPage.html) callback. 
[RebuildDirtyWidgetCallback](https://api.flutter.dev/flutter/widgets/RebuildDirtyWidgetCallback.html) = void Function([Element](https://api.flutter.dev/flutter/widgets/Element-class.html) e, [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) builtOnce)
    Signature for [debugOnRebuildDirtyWidget](https://api.flutter.dev/flutter/widgets/debugOnRebuildDirtyWidget.html) implementations. 
[RegisterServiceExtensionCallback](https://api.flutter.dev/flutter/widgets/RegisterServiceExtensionCallback.html) = void Function({required [ServiceExtensionCallback](https://api.flutter.dev/flutter/foundation/ServiceExtensionCallback.html) callback, required [String](https://api.flutter.dev/flutter/dart-core/String-class.html) name})
    Signature for a method that registers the service extension callback with the given name. 
[ReorderCallback](https://api.flutter.dev/flutter/widgets/ReorderCallback.html) = void Function([int](https://api.flutter.dev/flutter/dart-core/int-class.html) oldIndex, [int](https://api.flutter.dev/flutter/dart-core/int-class.html) newIndex)
    A callback used by [ReorderableList](https://api.flutter.dev/flutter/widgets/ReorderableList-class.html) to report that a list item has moved to a new position in the list. 
[ReorderItemProxyDecorator](https://api.flutter.dev/flutter/widgets/ReorderItemProxyDecorator.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) child, [int](https://api.flutter.dev/flutter/dart-core/int-class.html) index, [Animation](https://api.flutter.dev/flutter/animation/Animation-class.html)<[double](https://api.flutter.dev/flutter/dart-core/double-class.html)> animation)
    Signature for the builder callback used to decorate the dragging item in [ReorderableList](https://api.flutter.dev/flutter/widgets/ReorderableList-class.html) and [SliverReorderableList](https://api.flutter.dev/flutter/widgets/SliverReorderableList-class.html). 
[RestorableRouteBuilder](https://api.flutter.dev/flutter/widgets/RestorableRouteBuilder.html)<T> = [Route](https://api.flutter.dev/flutter/widgets/Route-class.html)<T> Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arguments)
    Creates a [Route](https://api.flutter.dev/flutter/widgets/Route-class.html) that is to be added to a [Navigator](https://api.flutter.dev/flutter/widgets/Navigator-class.html). 
[RouteCompletionCallback](https://api.flutter.dev/flutter/widgets/RouteCompletionCallback.html)<T> = void Function(T result)
    A callback to handle the result of a completed [Route](https://api.flutter.dev/flutter/widgets/Route-class.html). 
[RouteFactory](https://api.flutter.dev/flutter/widgets/RouteFactory.html) = [Route](https://api.flutter.dev/flutter/widgets/Route-class.html)? Function([RouteSettings](https://api.flutter.dev/flutter/widgets/RouteSettings-class.html) settings)
    Creates a route for the given route settings. 
[RouteListFactory](https://api.flutter.dev/flutter/widgets/RouteListFactory.html) = [List](https://api.flutter.dev/flutter/dart-core/List-class.html)<[Route](https://api.flutter.dev/flutter/widgets/Route-class.html)> Function([NavigatorState](https://api.flutter.dev/flutter/widgets/NavigatorState-class.html) navigator, [String](https://api.flutter.dev/flutter/dart-core/String-class.html) initialRoute)
    Creates a series of one or more routes. 
[RoutePageBuilder](https://api.flutter.dev/flutter/widgets/RoutePageBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [Animation](https://api.flutter.dev/flutter/animation/Animation-class.html)<[double](https://api.flutter.dev/flutter/dart-core/double-class.html)> animation, [Animation](https://api.flutter.dev/flutter/animation/Animation-class.html)<[double](https://api.flutter.dev/flutter/dart-core/double-class.html)> secondaryAnimation)
    Signature for the function that builds a route's primary contents. Used in [PageRouteBuilder](https://api.flutter.dev/flutter/widgets/PageRouteBuilder-class.html) and [showGeneralDialog](https://api.flutter.dev/flutter/widgets/showGeneralDialog.html). 
[RoutePredicate](https://api.flutter.dev/flutter/widgets/RoutePredicate.html) = [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) Function([Route](https://api.flutter.dev/flutter/widgets/Route-class.html) route)
    Signature for the [Navigator.popUntil](https://api.flutter.dev/flutter/widgets/Navigator/popUntil.html) predicate argument. 
[RoutePresentationCallback](https://api.flutter.dev/flutter/widgets/RoutePresentationCallback.html) = [String](https://api.flutter.dev/flutter/dart-core/String-class.html) Function([NavigatorState](https://api.flutter.dev/flutter/widgets/NavigatorState-class.html) navigator, [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)? arguments)
    A callback that given some arguments and a navigator adds a new restorable route to that navigator and returns the opaque ID of that new route. 
[RouteTransitionsBuilder](https://api.flutter.dev/flutter/widgets/RouteTransitionsBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [Animation](https://api.flutter.dev/flutter/animation/Animation-class.html)<[double](https://api.flutter.dev/flutter/dart-core/double-class.html)> animation, [Animation](https://api.flutter.dev/flutter/animation/Animation-class.html)<[double](https://api.flutter.dev/flutter/dart-core/double-class.html)> secondaryAnimation, [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) child)
    Signature for the function that builds a route's transitions. Used in [PageRouteBuilder](https://api.flutter.dev/flutter/widgets/PageRouteBuilder-class.html) and [showGeneralDialog](https://api.flutter.dev/flutter/widgets/showGeneralDialog.html). 
[ScrollableWidgetBuilder](https://api.flutter.dev/flutter/widgets/ScrollableWidgetBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [ScrollController](https://api.flutter.dev/flutter/widgets/ScrollController-class.html) scrollController)
    The signature of a method that provides a [BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) and [ScrollController](https://api.flutter.dev/flutter/widgets/ScrollController-class.html) for building a widget that may overflow the draggable [Axis](https://api.flutter.dev/flutter/painting/Axis.html) of the containing [DraggableScrollableSheet](https://api.flutter.dev/flutter/widgets/DraggableScrollableSheet-class.html). 
[ScrollIncrementCalculator](https://api.flutter.dev/flutter/widgets/ScrollIncrementCalculator.html) = [double](https://api.flutter.dev/flutter/dart-core/double-class.html) Function([ScrollIncrementDetails](https://api.flutter.dev/flutter/widgets/ScrollIncrementDetails-class.html) details)
    A typedef for a function that can calculate the offset for a type of scroll increment given a [ScrollIncrementDetails](https://api.flutter.dev/flutter/widgets/ScrollIncrementDetails-class.html). 
[ScrollNotificationCallback](https://api.flutter.dev/flutter/widgets/ScrollNotificationCallback.html) = void Function([ScrollNotification](https://api.flutter.dev/flutter/widgets/ScrollNotification-class.html) notification)
    A [ScrollNotification](https://api.flutter.dev/flutter/widgets/ScrollNotification-class.html) listener for [ScrollNotificationObserver](https://api.flutter.dev/flutter/widgets/ScrollNotificationObserver-class.html). 
[ScrollNotificationPredicate](https://api.flutter.dev/flutter/widgets/ScrollNotificationPredicate.html) = [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) Function([ScrollNotification](https://api.flutter.dev/flutter/widgets/ScrollNotification-class.html) notification)
    A predicate for [ScrollNotification](https://api.flutter.dev/flutter/widgets/ScrollNotification-class.html), used to customize widgets that listen to notifications from their children. 
[SelectableRegionContextMenuBuilder](https://api.flutter.dev/flutter/widgets/SelectableRegionContextMenuBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [SelectableRegionState](https://api.flutter.dev/flutter/widgets/SelectableRegionState-class.html) selectableRegionState)
    Signature for a widget builder that builds a context menu for the given [SelectableRegionState](https://api.flutter.dev/flutter/widgets/SelectableRegionState-class.html). 
[SelectionChangedCallback](https://api.flutter.dev/flutter/widgets/SelectionChangedCallback.html) = void Function([TextSelection](https://api.flutter.dev/flutter/services/TextSelection-class.html) selection, [SelectionChangedCause](https://api.flutter.dev/flutter/services/SelectionChangedCause.html)? cause)
    Signature for the callback that reports when the user changes the selection (including the cursor location). 
[SemanticIndexCallback](https://api.flutter.dev/flutter/widgets/SemanticIndexCallback.html) = [int](https://api.flutter.dev/flutter/dart-core/int-class.html)? Function([Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) widget, [int](https://api.flutter.dev/flutter/dart-core/int-class.html) localIndex)
    A callback which produces a semantic index given a widget and the local index. 
[SemanticsBuilderCallback](https://api.flutter.dev/flutter/rendering/SemanticsBuilderCallback.html) = [List](https://api.flutter.dev/flutter/dart-core/List-class.html)<[CustomPainterSemantics](https://api.flutter.dev/flutter/rendering/CustomPainterSemantics-class.html)> Function([Size](https://api.flutter.dev/flutter/dart-ui/Size-class.html) size)
    Signature of the function returned by [CustomPainter.semanticsBuilder](https://api.flutter.dev/flutter/rendering/CustomPainter/semanticsBuilder.html). 
[ShaderCallback](https://api.flutter.dev/flutter/rendering/ShaderCallback.html) = [Shader](https://api.flutter.dev/flutter/dart-ui/Shader-class.html) Function([Rect](https://api.flutter.dev/flutter/dart-ui/Rect-class.html) bounds)
    Signature for a function that creates a [Shader](https://api.flutter.dev/flutter/dart-ui/Shader-class.html) for a given [Rect](https://api.flutter.dev/flutter/dart-ui/Rect-class.html). 
[ShaderWarmUpImageCallback](https://api.flutter.dev/flutter/painting/ShaderWarmUpImageCallback.html) = [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) Function([Image](https://api.flutter.dev/flutter/dart-ui/Image-class.html))
    The signature of [debugCaptureShaderWarmUpImage](https://api.flutter.dev/flutter/painting/debugCaptureShaderWarmUpImage.html). 
[ShaderWarmUpPictureCallback](https://api.flutter.dev/flutter/painting/ShaderWarmUpPictureCallback.html) = [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) Function([Picture](https://api.flutter.dev/flutter/dart-ui/Picture-class.html))
    The signature of [debugCaptureShaderWarmUpPicture](https://api.flutter.dev/flutter/painting/debugCaptureShaderWarmUpPicture.html). 
[SharedAppDataInitCallback](https://api.flutter.dev/flutter/widgets/SharedAppDataInitCallback.html)<T> = T Function()
    The type of the [SharedAppData.getValue](https://api.flutter.dev/flutter/widgets/SharedAppData/getValue.html) init parameter. 
[SliverLayoutWidgetBuilder](https://api.flutter.dev/flutter/widgets/SliverLayoutWidgetBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [SliverConstraints](https://api.flutter.dev/flutter/rendering/SliverConstraints-class.html) constraints)
    The signature of the [SliverLayoutBuilder](https://api.flutter.dev/flutter/widgets/SliverLayoutBuilder-class.html) builder function. 
[StatefulWidgetBuilder](https://api.flutter.dev/flutter/widgets/StatefulWidgetBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [StateSetter](https://api.flutter.dev/flutter/widgets/StateSetter.html) setState)
    Signature for the builder callback used by [StatefulBuilder](https://api.flutter.dev/flutter/widgets/StatefulBuilder-class.html). 
[StateSetter](https://api.flutter.dev/flutter/widgets/StateSetter.html) = void Function([VoidCallback](https://api.flutter.dev/flutter/dart-ui/VoidCallback.html) fn)
    The signature of [State.setState](https://api.flutter.dev/flutter/widgets/State/setState.html) functions. 
[TapRegionCallback](https://api.flutter.dev/flutter/widgets/TapRegionCallback.html) = void Function([PointerDownEvent](https://api.flutter.dev/flutter/gestures/PointerDownEvent-class.html) event)
    The type of callback that [TapRegion.onTapOutside](https://api.flutter.dev/flutter/widgets/TapRegion/onTapOutside.html) and [TapRegion.onTapInside](https://api.flutter.dev/flutter/widgets/TapRegion/onTapInside.html) take. 
[ToolbarBuilder](https://api.flutter.dev/flutter/widgets/ToolbarBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) child)
    The type for a Function that builds a toolbar's container with the given child. 
[TransitionBuilder](https://api.flutter.dev/flutter/widgets/TransitionBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html)? child)
    A builder that builds a widget given a child. 
[TweenConstructor](https://api.flutter.dev/flutter/widgets/TweenConstructor.html)<T extends [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)> = [Tween](https://api.flutter.dev/flutter/animation/Tween-class.html)<T> Function(T targetValue)
    Signature for a [Tween](https://api.flutter.dev/flutter/animation/Tween-class.html) factory. 
[TweenVisitor](https://api.flutter.dev/flutter/widgets/TweenVisitor.html)<T extends [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html)> = [Tween](https://api.flutter.dev/flutter/animation/Tween-class.html)<T>? Function([Tween](https://api.flutter.dev/flutter/animation/Tween-class.html)<T>? tween, T targetValue, [TweenConstructor](https://api.flutter.dev/flutter/widgets/TweenConstructor.html)<T> constructor)
    Signature for callbacks passed to [ImplicitlyAnimatedWidgetState.forEachTween](https://api.flutter.dev/flutter/widgets/ImplicitlyAnimatedWidgetState/forEachTween.html). 
[ValueChanged](https://api.flutter.dev/flutter/foundation/ValueChanged.html)<T> = void Function(T value)
    Signature for callbacks that report that an underlying value has changed. 
[ValueGetter](https://api.flutter.dev/flutter/foundation/ValueGetter.html)<T> = T Function()
    Signature for callbacks that are to report a value on demand. 
[ValueListenableTransformer](https://api.flutter.dev/flutter/animation/ValueListenableTransformer.html)<T> = T Function(T)
    Signature for method used to transform values in [Animation.fromValueListenable](https://api.flutter.dev/flutter/animation/Animation/Animation.fromValueListenable.html). 
[ValueSetter](https://api.flutter.dev/flutter/foundation/ValueSetter.html)<T> = void Function(T value)
    Signature for callbacks that report that a value has been set. 
[ValueWidgetBuilder](https://api.flutter.dev/flutter/widgets/ValueWidgetBuilder.html)<T> = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, T value, [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html)? child)
    Builds a [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) when given a concrete value of a [ValueListenable<T>](https://api.flutter.dev/flutter/foundation/ValueListenable-class.html). 
[ViewportBuilder](https://api.flutter.dev/flutter/widgets/ViewportBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context, [ViewportOffset](https://api.flutter.dev/flutter/rendering/ViewportOffset-class.html) position)
    Signature used by [Scrollable](https://api.flutter.dev/flutter/widgets/Scrollable-class.html) to build the viewport through which the scrollable content is displayed. 
[VoidCallback](https://api.flutter.dev/flutter/dart-ui/VoidCallback.html) = void Function()
    Signature of callbacks that have no arguments and return no data. 
[WidgetBuilder](https://api.flutter.dev/flutter/widgets/WidgetBuilder.html) = [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) Function([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context)
    Signature for a function that creates a widget, e.g. [StatelessWidget.build](https://api.flutter.dev/flutter/widgets/StatelessWidget/build.html) or [State.build](https://api.flutter.dev/flutter/widgets/State/build.html). 
[WillPopCallback](https://api.flutter.dev/flutter/widgets/WillPopCallback.html) = [Future](https://api.flutter.dev/flutter/dart-async/Future-class.html)<[bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)> Function()
    Signature for a callback that verifies that it's OK to call [Navigator.pop](https://api.flutter.dev/flutter/widgets/Navigator/pop.html). 

Exceptions / Errors

[FlutterError](https://api.flutter.dev/flutter/foundation/FlutterError-class.html)
    Error class used to report Flutter-specific assertion failures and contract violations. 
[NetworkImageLoadException](https://api.flutter.dev/flutter/painting/NetworkImageLoadException-class.html)
    The exception thrown when the HTTP request to load a network image fails. 
[TickerCanceled](https://api.flutter.dev/flutter/scheduler/TickerCanceled-class.html)
    Exception thrown by [Ticker](https://api.flutter.dev/flutter/scheduler/Ticker-class.html) objects on the [TickerFuture.orCancel](https://api.flutter.dev/flutter/scheduler/TickerFuture/orCancel.html) future when the ticker is canceled.