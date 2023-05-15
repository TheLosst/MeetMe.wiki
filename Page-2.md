dart:ui library

Built-in types and core primitives for a Flutter application.

To use, import dart:ui.

This library exposes the lowest-level services that Flutter frameworks use to bootstrap applications, such as classes for driving the input, graphics text, layout, and rendering subsystems.
Classes

[AccessibilityFeatures](https://api.flutter.dev/flutter/dart-ui/AccessibilityFeatures-class.html)
    Additional accessibility features that may be enabled by the platform. 
[BackdropFilterEngineLayer](https://api.flutter.dev/flutter/dart-ui/BackdropFilterEngineLayer-class.html)
    An opaque handle to a backdrop filter engine layer. 
[CallbackHandle](https://api.flutter.dev/flutter/dart-ui/CallbackHandle-class.html)
    A wrapper for a raw callback handle. 
[Canvas](https://api.flutter.dev/flutter/dart-ui/Canvas-class.html)
    An interface for recording graphical operations. 
[ChannelBuffers](https://api.flutter.dev/flutter/dart-ui/ChannelBuffers-class.html)
    The buffering and dispatch mechanism for messages sent by plugins on the engine side to their corresponding plugin code on the framework side. 
[ClipPathEngineLayer](https://api.flutter.dev/flutter/dart-ui/ClipPathEngineLayer-class.html)
    An opaque handle to a clip path engine layer. 
[ClipRectEngineLayer](https://api.flutter.dev/flutter/dart-ui/ClipRectEngineLayer-class.html)
    An opaque handle to a clip rect engine layer. 
[ClipRRectEngineLayer](https://api.flutter.dev/flutter/dart-ui/ClipRRectEngineLayer-class.html)
    An opaque handle to a clip rounded rect engine layer. 
[Codec](https://api.flutter.dev/flutter/dart-ui/Codec-class.html)
    A handle to an image codec. 
[Color](https://api.flutter.dev/flutter/dart-ui/Color-class.html)
    An immutable 32 bit color value in ARGB format. 
[ColorFilter](https://api.flutter.dev/flutter/dart-ui/ColorFilter-class.html)
    A description of a color filter to apply when drawing a shape or compositing a layer with a particular [Paint](https://api.flutter.dev/flutter/dart-ui/Paint-class.html). A color filter is a function that takes two colors, and outputs one color. When applied during compositing, it is independently applied to each pixel of the layer being drawn before the entire layer is merged with the destination. 
[ColorFilterEngineLayer](https://api.flutter.dev/flutter/dart-ui/ColorFilterEngineLayer-class.html)
    An opaque handle to a color filter engine layer. 
[DartPluginRegistrant](https://api.flutter.dev/flutter/dart-ui/DartPluginRegistrant-class.html)
    Helper functions for Dart Plugin Registrants. 
[DisplayFeature](https://api.flutter.dev/flutter/dart-ui/DisplayFeature-class.html)
    Area of the display that may be obstructed by a hardware feature. 
[EngineLayer](https://api.flutter.dev/flutter/dart-ui/EngineLayer-class.html)
    A handle for the framework to hold and retain an engine layer across frames. 
[FlutterView](https://api.flutter.dev/flutter/dart-ui/FlutterView-class.html)
    A view into which a Flutter [Scene](https://api.flutter.dev/flutter/dart-ui/Scene-class.html) is drawn. 
[FontFeature](https://api.flutter.dev/flutter/dart-ui/FontFeature-class.html)
    A feature tag and value that affect the selection of glyphs in a font. 
[FontVariation](https://api.flutter.dev/flutter/dart-ui/FontVariation-class.html)
    An axis tag and value that can be used to customize variable fonts. 
[FontWeight](https://api.flutter.dev/flutter/dart-ui/FontWeight-class.html)
    The thickness of the glyphs used to draw the text 
[FragmentProgram](https://api.flutter.dev/flutter/dart-ui/FragmentProgram-class.html)
    An instance of [FragmentProgram](https://api.flutter.dev/flutter/dart-ui/FragmentProgram-class.html) creates [Shader](https://api.flutter.dev/flutter/dart-ui/Shader-class.html) objects (as used by [Paint.shader](https://api.flutter.dev/flutter/dart-ui/Paint/shader.html)). 
[FragmentShader](https://api.flutter.dev/flutter/dart-ui/FragmentShader-class.html)
    A [Shader](https://api.flutter.dev/flutter/dart-ui/Shader-class.html) generated from a [FragmentProgram](https://api.flutter.dev/flutter/dart-ui/FragmentProgram-class.html). 
[FrameData](https://api.flutter.dev/flutter/dart-ui/FrameData-class.html)
    Additional data available on each flutter frame. 
[FrameInfo](https://api.flutter.dev/flutter/dart-ui/FrameInfo-class.html)
    Information for a single frame of an animation. 
[FrameTiming](https://api.flutter.dev/flutter/dart-ui/FrameTiming-class.html)
    Time-related performance metrics of a frame. 
[GestureSettings](https://api.flutter.dev/flutter/dart-ui/GestureSettings-class.html)
    Platform specific configuration for gesture behavior, such as touch slop. 
[Gradient](https://api.flutter.dev/flutter/dart-ui/Gradient-class.html)
    A shader (as used by [Paint.shader](https://api.flutter.dev/flutter/dart-ui/Paint/shader.html)) that renders a color gradient. 
[Image](https://api.flutter.dev/flutter/dart-ui/Image-class.html)
    Opaque handle to raw decoded image data (pixels). 
[ImageDescriptor](https://api.flutter.dev/flutter/dart-ui/ImageDescriptor-class.html)
    A descriptor of data that can be turned into an [Image](https://api.flutter.dev/flutter/dart-ui/Image-class.html) via a [Codec](https://api.flutter.dev/flutter/dart-ui/Codec-class.html). 
[ImageFilter](https://api.flutter.dev/flutter/dart-ui/ImageFilter-class.html)
    A filter operation to apply to a raster image. 
[ImageFilterEngineLayer](https://api.flutter.dev/flutter/dart-ui/ImageFilterEngineLayer-class.html)
    An opaque handle to an image filter engine layer. 
[ImageShader](https://api.flutter.dev/flutter/dart-ui/ImageShader-class.html)
    A shader (as used by [Paint.shader](https://api.flutter.dev/flutter/dart-ui/Paint/shader.html)) that tiles an image. 
[ImmutableBuffer](https://api.flutter.dev/flutter/dart-ui/ImmutableBuffer-class.html)
    A handle to a read-only byte buffer that is managed by the engine. 
[IsolateNameServer](https://api.flutter.dev/flutter/dart-ui/IsolateNameServer-class.html)
    Static methods to allow for simple sharing of [SendPort](https://api.flutter.dev/flutter/dart-isolate/SendPort-class.html)s across [Isolate](https://api.flutter.dev/flutter/dart-isolate/Isolate-class.html)s. 
[KeyData](https://api.flutter.dev/flutter/dart-ui/KeyData-class.html)
    Information about a key event. 
[LineMetrics](https://api.flutter.dev/flutter/dart-ui/LineMetrics-class.html)
    [LineMetrics](https://api.flutter.dev/flutter/dart-ui/LineMetrics-class.html) stores the measurements and statistics of a single line in the paragraph. 
[Locale](https://api.flutter.dev/flutter/dart-ui/Locale-class.html)
    An identifier used to select a user's language and formatting preferences. 
[LocaleStringAttribute](https://api.flutter.dev/flutter/dart-ui/LocaleStringAttribute-class.html)
    A string attribute that causes the assistive technologies, e.g. VoiceOver, to treat string as a certain language. 
[MaskFilter](https://api.flutter.dev/flutter/dart-ui/MaskFilter-class.html)
    A mask filter to apply to shapes as they are painted. A mask filter is a function that takes a bitmap of color pixels, and returns another bitmap of color pixels. 
[Offset](https://api.flutter.dev/flutter/dart-ui/Offset-class.html)
    An immutable 2D floating-point offset. 
[OffsetBase](https://api.flutter.dev/flutter/dart-ui/OffsetBase-class.html)
    Base class for [Size](https://api.flutter.dev/flutter/dart-ui/Size-class.html) and [Offset](https://api.flutter.dev/flutter/dart-ui/Offset-class.html), which are both ways to describe a distance as a two-dimensional axis-aligned vector. 
[OffsetEngineLayer](https://api.flutter.dev/flutter/dart-ui/OffsetEngineLayer-class.html)
    An opaque handle to an offset engine layer. 
[OpacityEngineLayer](https://api.flutter.dev/flutter/dart-ui/OpacityEngineLayer-class.html)
    An opaque handle to an opacity engine layer. 
[Paint](https://api.flutter.dev/flutter/dart-ui/Paint-class.html)
    A description of the style to use when drawing on a [Canvas](https://api.flutter.dev/flutter/dart-ui/Canvas-class.html). 
[Paragraph](https://api.flutter.dev/flutter/dart-ui/Paragraph-class.html)
    A paragraph of text. 
[ParagraphBuilder](https://api.flutter.dev/flutter/dart-ui/ParagraphBuilder-class.html)
    Builds a [Paragraph](https://api.flutter.dev/flutter/dart-ui/Paragraph-class.html) containing text with the given styling information. 
[ParagraphConstraints](https://api.flutter.dev/flutter/dart-ui/ParagraphConstraints-class.html)
    Layout constraints for [Paragraph](https://api.flutter.dev/flutter/dart-ui/Paragraph-class.html) objects. 
[ParagraphStyle](https://api.flutter.dev/flutter/dart-ui/ParagraphStyle-class.html)
    An opaque object that determines the configuration used by [ParagraphBuilder](https://api.flutter.dev/flutter/dart-ui/ParagraphBuilder-class.html) to position lines within a [Paragraph](https://api.flutter.dev/flutter/dart-ui/Paragraph-class.html) of text. 
[Path](https://api.flutter.dev/flutter/dart-ui/Path-class.html)
    A complex, one-dimensional subset of a plane. 
[PathMetric](https://api.flutter.dev/flutter/dart-ui/PathMetric-class.html)
    Utilities for measuring a [Path](https://api.flutter.dev/flutter/dart-ui/Path-class.html) and extracting sub-paths. 
[PathMetricIterator](https://api.flutter.dev/flutter/dart-ui/PathMetricIterator-class.html)
    Used by [PathMetrics](https://api.flutter.dev/flutter/dart-ui/PathMetrics-class.html) to track iteration from one segment of a path to the next for measurement. 
[PathMetrics](https://api.flutter.dev/flutter/dart-ui/PathMetrics-class.html)
    An iterable collection of [PathMetric](https://api.flutter.dev/flutter/dart-ui/PathMetric-class.html) objects describing a [Path](https://api.flutter.dev/flutter/dart-ui/Path-class.html). 
[PhysicalShapeEngineLayer](https://api.flutter.dev/flutter/dart-ui/PhysicalShapeEngineLayer-class.html)
    An opaque handle to a physical shape engine layer. 
[Picture](https://api.flutter.dev/flutter/dart-ui/Picture-class.html)
    An object representing a sequence of recorded graphical operations. 
[PictureRecorder](https://api.flutter.dev/flutter/dart-ui/PictureRecorder-class.html)
    Records a [Picture](https://api.flutter.dev/flutter/dart-ui/Picture-class.html) containing a sequence of graphical operations. 
[PlatformDispatcher](https://api.flutter.dev/flutter/dart-ui/PlatformDispatcher-class.html)
    Platform event dispatcher singleton. 
[PluginUtilities](https://api.flutter.dev/flutter/dart-ui/PluginUtilities-class.html)
    Functionality for Flutter plugin authors. 
[PointerData](https://api.flutter.dev/flutter/dart-ui/PointerData-class.html)
    Information about the state of a pointer. 
[PointerDataPacket](https://api.flutter.dev/flutter/dart-ui/PointerDataPacket-class.html)
    A sequence of reports about the state of pointers. 
[Radius](https://api.flutter.dev/flutter/dart-ui/Radius-class.html)
    A radius for either circular or elliptical shapes. 
[Rect](https://api.flutter.dev/flutter/dart-ui/Rect-class.html)
    An immutable, 2D, axis-aligned, floating-point rectangle whose coordinates are relative to a given origin. 
[RootIsolateToken](https://api.flutter.dev/flutter/dart-ui/RootIsolateToken-class.html)
    A token that represents a root isolate. 
[RRect](https://api.flutter.dev/flutter/dart-ui/RRect-class.html)
    An immutable rounded rectangle with the custom radii for all four corners. 
[RSTransform](https://api.flutter.dev/flutter/dart-ui/RSTransform-class.html)
    A transform consisting of a translation, a rotation, and a uniform scale. 
[Scene](https://api.flutter.dev/flutter/dart-ui/Scene-class.html)
    An opaque object representing a composited scene. 
[SceneBuilder](https://api.flutter.dev/flutter/dart-ui/SceneBuilder-class.html)
    Builds a [Scene](https://api.flutter.dev/flutter/dart-ui/Scene-class.html) containing the given visuals. 
[SemanticsAction](https://api.flutter.dev/flutter/dart-ui/SemanticsAction-class.html)
    The possible actions that can be conveyed from the operating system accessibility APIs to a semantics node. 
[SemanticsFlag](https://api.flutter.dev/flutter/dart-ui/SemanticsFlag-class.html)
    A Boolean value that can be associated with a semantics node. 
[SemanticsUpdate](https://api.flutter.dev/flutter/dart-ui/SemanticsUpdate-class.html)
    An opaque object representing a batch of semantics updates. 
[SemanticsUpdateBuilder](https://api.flutter.dev/flutter/dart-ui/SemanticsUpdateBuilder-class.html)
    An object that creates [SemanticsUpdate](https://api.flutter.dev/flutter/dart-ui/SemanticsUpdate-class.html) objects. 
[Shader](https://api.flutter.dev/flutter/dart-ui/Shader-class.html)
    Base class for objects such as [Gradient](https://api.flutter.dev/flutter/dart-ui/Gradient-class.html) and [ImageShader](https://api.flutter.dev/flutter/dart-ui/ImageShader-class.html) which correspond to shaders as used by [Paint.shader](https://api.flutter.dev/flutter/dart-ui/Paint/shader.html). 
[ShaderMaskEngineLayer](https://api.flutter.dev/flutter/dart-ui/ShaderMaskEngineLayer-class.html)
    An opaque handle to a shader mask engine layer. 
[Shadow](https://api.flutter.dev/flutter/dart-ui/Shadow-class.html)
    A single shadow. 
[SingletonFlutterWindow](https://api.flutter.dev/flutter/dart-ui/SingletonFlutterWindow-class.html)
    Deprecated. Will be removed in a future version of Flutter. 
[Size](https://api.flutter.dev/flutter/dart-ui/Size-class.html)
    Holds a 2D floating-point size. 
[SpellOutStringAttribute](https://api.flutter.dev/flutter/dart-ui/SpellOutStringAttribute-class.html)
    A string attribute that causes the assistive technologies, e.g. VoiceOver, to spell out the string character by character. 
[StringAttribute](https://api.flutter.dev/flutter/dart-ui/StringAttribute-class.html)
    An abstract interface for string attributes that affects how assistive technologies, e.g. VoiceOver or TalkBack, treat the text. 
[StrutStyle](https://api.flutter.dev/flutter/dart-ui/StrutStyle-class.html)
    See also: 
[Tangent](https://api.flutter.dev/flutter/dart-ui/Tangent-class.html)
    The geometric description of a tangent: the angle at a point. 
[TargetImageSize](https://api.flutter.dev/flutter/dart-ui/TargetImageSize-class.html)
    A specification of the size to which an image should be decoded. 
[TextBox](https://api.flutter.dev/flutter/dart-ui/TextBox-class.html)
    A rectangle enclosing a run of text. 
[TextDecoration](https://api.flutter.dev/flutter/dart-ui/TextDecoration-class.html)
    A linear decoration to draw near the text. 
[TextHeightBehavior](https://api.flutter.dev/flutter/dart-ui/TextHeightBehavior-class.html)
    Defines how to apply TextStyle.height over and under text. 
[TextPosition](https://api.flutter.dev/flutter/dart-ui/TextPosition-class.html)
    A position in a string of text. 
[TextRange](https://api.flutter.dev/flutter/dart-ui/TextRange-class.html)
    A range of characters in a string of text. 
[TextStyle](https://api.flutter.dev/flutter/dart-ui/TextStyle-class.html)
    An opaque object that determines the size, position, and rendering of text. 
[TransformEngineLayer](https://api.flutter.dev/flutter/dart-ui/TransformEngineLayer-class.html)
    An opaque handle to a transform engine layer. 
[Vertices](https://api.flutter.dev/flutter/dart-ui/Vertices-class.html)
    A set of vertex data used by [Canvas.drawVertices](https://api.flutter.dev/flutter/dart-ui/Canvas/drawVertices.html). 
[ViewPadding](https://api.flutter.dev/flutter/dart-ui/ViewPadding-class.html)
    A representation of distances for each of the four edges of a rectangle, used to encode the view insets and padding that applications should place around their user interface, as exposed by [FlutterView.viewInsets](https://api.flutter.dev/flutter/dart-ui/FlutterView/viewInsets.html) and [FlutterView.padding](https://api.flutter.dev/flutter/dart-ui/FlutterView/padding.html). View insets and padding are preferably read via [MediaQuery.of](https://api.flutter.dev/flutter/widgets/MediaQuery/of.html).