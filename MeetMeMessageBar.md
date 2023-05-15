MeetMeMessageBar class [Null safety](https://dart.dev/null-safety)

Normal Message bar with more actions

following attributes can be modified
BOOLEANS

[replying](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/replying.html) is additional reply widget top of the message bar
STRINGS

[replyingTo](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/replyingTo.html) is a string to tag the replying message
WIDGETS

[actions](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/actions.html) are the additional leading action buttons like camera and file select
COLORS

[replyWidgetColor](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/replyWidgetColor.html) is reply widget color [replyIconColor](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/replyIconColor.html) is the reply icon color on the left side of reply widget [replyCloseColor](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/replyCloseColor.html) is the close icon color on the right side of the reply widget [messageBarColor](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/messageBarColor.html) is the color of the message bar [sendButtonColor](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/sendButtonColor.html) is the color of the send button
METHODS

[onTextChanged](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/onTextChanged.html) is function which triggers after text every text change [onSend](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/onSend.html) is send button action [onTapCloseReply](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/onTapCloseReply.html) is close button action of the close button on the reply widget usually change [replying](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/replying.html) attribute to false

Inheritance

        [Object](https://api.flutter.dev/flutter/dart-core/Object-class.html) [DiagnosticableTree](https://api.flutter.dev/flutter/foundation/DiagnosticableTree-class.html) [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) [StatelessWidget](https://api.flutter.dev/flutter/widgets/StatelessWidget-class.html) MeetMeMessageBar 

Constructors

[MeetMeMessageBar](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/MeetMeMessageBar.html)({[bool](https://api.flutter.dev/flutter/dart-core/bool-class.html) replying = false, [String](https://api.flutter.dev/flutter/dart-core/String-class.html) replyingTo = "", [List](https://api.flutter.dev/flutter/dart-core/List-class.html)<[Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html)> actions = const [], [Color](https://api.flutter.dev/flutter/dart-ui/Color-class.html) replyWidgetColor = const Color(0xffF4F4F5), [Color](https://api.flutter.dev/flutter/dart-ui/Color-class.html) replyIconColor = Colors.blue, [Color](https://api.flutter.dev/flutter/dart-ui/Color-class.html) replyCloseColor = Colors.black12, [Color](https://api.flutter.dev/flutter/dart-ui/Color-class.html) messageBarColor = const Color(0xffF4F4F5), [Color](https://api.flutter.dev/flutter/dart-ui/Color-class.html) sendButtonColor = Colors.blue, void onTextChanged([String](https://api.flutter.dev/flutter/dart-core/String-class.html))?, void onSend([String](https://api.flutter.dev/flutter/dart-core/String-class.html))?, void onTapCloseReply()?})
    [MeetMeMessageBar](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar-class.html) constructor 

Properties

[actions](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/actions.html) → [List](https://api.flutter.dev/flutter/dart-core/List-class.html)<[Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html)>
    final
[hashCode](https://api.flutter.dev/flutter/widgets/Widget/hashCode.html) → [int](https://api.flutter.dev/flutter/dart-core/int-class.html)
    The hash code for this object.
    @[nonVirtual](https://pub.dev/documentation/meta/1.7.0/meta/nonVirtual-constant.html), read-only, inherited
[key](https://api.flutter.dev/flutter/widgets/Widget/key.html) → [Key](https://api.flutter.dev/flutter/foundation/Key-class.html)?
    Controls how one widget replaces another widget in the tree.
    final, inherited
[messageBarColor](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/messageBarColor.html) → [Color](https://api.flutter.dev/flutter/dart-ui/Color-class.html)
    final
[onSend](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/onSend.html) → (void Function?([String](https://api.flutter.dev/flutter/dart-core/String-class.html))?)
    final
[onTapCloseReply](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/onTapCloseReply.html) → (void Function?()?)
    final
[onTextChanged](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/onTextChanged.html) → (void Function?([String](https://api.flutter.dev/flutter/dart-core/String-class.html))?)
    final
[replyCloseColor](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/replyCloseColor.html) → [Color](https://api.flutter.dev/flutter/dart-ui/Color-class.html)
    final
[replyIconColor](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/replyIconColor.html) → [Color](https://api.flutter.dev/flutter/dart-ui/Color-class.html)
    final
[replying](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/replying.html) → [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    final
[replyingTo](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/replyingTo.html) → [String](https://api.flutter.dev/flutter/dart-core/String-class.html)
    final
[replyWidgetColor](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/replyWidgetColor.html) → [Color](https://api.flutter.dev/flutter/dart-ui/Color-class.html)
    final
[runtimeType](https://api.flutter.dev/flutter/dart-core/Object/runtimeType.html) → [Type](https://api.flutter.dev/flutter/dart-core/Type-class.html)
    A representation of the runtime type of the object.
    read-only, inherited
[sendButtonColor](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/sendButtonColor.html) → [Color](https://api.flutter.dev/flutter/dart-ui/Color-class.html)
    final

Methods

[build](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar/build.html)([BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context) → [Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html)
    [MeetMeMessageBar](file:///C:/Users/ALEX2/AndroidStudioProjects/MeetMe/doc/api/Utils_MeetMeMessageBar/MeetMeMessageBar-class.html) builder method
    override
[createElement](https://api.flutter.dev/flutter/widgets/StatelessWidget/createElement.html)() → [StatelessElement](https://api.flutter.dev/flutter/widgets/StatelessElement-class.html)
    Creates a [StatelessElement](https://api.flutter.dev/flutter/widgets/StatelessElement-class.html) to manage this widget's location in the tree.
    inherited
[debugDescribeChildren](https://api.flutter.dev/flutter/foundation/DiagnosticableTree/debugDescribeChildren.html)() → [List](https://api.flutter.dev/flutter/dart-core/List-class.html)<[DiagnosticsNode](https://api.flutter.dev/flutter/foundation/DiagnosticsNode-class.html)>
    Returns a list of DiagnosticsNode objects describing this node's children.
    @[protected](https://pub.dev/documentation/meta/1.7.0/meta/protected-constant.html), inherited
[debugFillProperties](https://api.flutter.dev/flutter/widgets/Widget/debugFillProperties.html)([DiagnosticPropertiesBuilder](https://api.flutter.dev/flutter/foundation/DiagnosticPropertiesBuilder-class.html) properties) → void
    Add additional properties associated with the node.
    inherited
[noSuchMethod](https://api.flutter.dev/flutter/dart-core/Object/noSuchMethod.html)([Invocation](https://api.flutter.dev/flutter/dart-core/Invocation-class.html) invocation) → dynamic
    Invoked when a non-existent method or property is accessed.
    inherited
[toDiagnosticsNode](https://api.flutter.dev/flutter/foundation/DiagnosticableTree/toDiagnosticsNode.html)({[String](https://api.flutter.dev/flutter/dart-core/String-class.html)? name, [DiagnosticsTreeStyle](https://api.flutter.dev/flutter/foundation/DiagnosticsTreeStyle.html)? style}) → [DiagnosticsNode](https://api.flutter.dev/flutter/foundation/DiagnosticsNode-class.html)
    Returns a debug representation of the object that is used by debugging tools and by [DiagnosticsNode.toStringDeep](https://api.flutter.dev/flutter/foundation/DiagnosticsNode/toStringDeep.html).
    inherited
[toString](https://api.flutter.dev/flutter/foundation/Diagnosticable/toString.html)({[DiagnosticLevel](https://api.flutter.dev/flutter/foundation/DiagnosticLevel.html) minLevel = DiagnosticLevel.info}) → [String](https://api.flutter.dev/flutter/dart-core/String-class.html)
    A string representation of this object.
    inherited
[toStringDeep](https://api.flutter.dev/flutter/foundation/DiagnosticableTree/toStringDeep.html)({[String](https://api.flutter.dev/flutter/dart-core/String-class.html) prefixLineOne = '', [String](https://api.flutter.dev/flutter/dart-core/String-class.html)? prefixOtherLines, [DiagnosticLevel](https://api.flutter.dev/flutter/foundation/DiagnosticLevel.html) minLevel = DiagnosticLevel.debug}) → [String](https://api.flutter.dev/flutter/dart-core/String-class.html)
    Returns a string representation of this node and its descendants.
    inherited
[toStringShallow](https://api.flutter.dev/flutter/foundation/DiagnosticableTree/toStringShallow.html)({[String](https://api.flutter.dev/flutter/dart-core/String-class.html) joiner = ', ', [DiagnosticLevel](https://api.flutter.dev/flutter/foundation/DiagnosticLevel.html) minLevel = DiagnosticLevel.debug}) → [String](https://api.flutter.dev/flutter/dart-core/String-class.html)
    Returns a one-line detailed description of the object.
    inherited
[toStringShort](https://api.flutter.dev/flutter/widgets/Widget/toStringShort.html)() → [String](https://api.flutter.dev/flutter/dart-core/String-class.html)
    A short, textual description of this widget.
    inherited

Operators

[operator ==](https://api.flutter.dev/flutter/widgets/Widget/operator_equals.html)([Object](https://api.flutter.dev/flutter/dart-core/Object-class.html) other) → [bool](https://api.flutter.dev/flutter/dart-core/bool-class.html)
    The equality operator.
    @[nonVirtual](https://pub.dev/documentation/meta/1.7.0/meta/nonVirtual-constant.html), inherited