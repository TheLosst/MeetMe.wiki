SearchCardMeetMe function [Null safety](https://dart.dev/null-safety)
[Widget](https://api.flutter.dev/flutter/widgets/Widget-class.html) SearchCardMeetMe(

    [BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html) context,
    [String](https://api.flutter.dev/flutter/dart-core/String-class.html) name,
    [String](https://api.flutter.dev/flutter/dart-core/String-class.html) description

)
Implementation

Widget SearchCardMeetMe(BuildContext context, String name, String description) {
  return Container(
      decoration: BoxDecoration(
          color: Color.fromRGBO(255, 239, 246, 1),
          boxShadow: [
            BoxShadow(
                blurRadius: 2,
                spreadRadius: 2,
                offset: Offset(0, 0),
                color: Colors.black38)
          ],
          borderRadius: BorderRadius.all(Radius.circular(15))),
      child: Column(
        children: [
          Image.network("lib/Temp/image 7.png"),
          SizedBox(
            width: 1,
            height: 7,
          ),
          Text(
            name,
            style: TextStyle(fontSize: 28, fontWeight: FontWeight.w600),
          ),
          SizedBox(
            width: 1,
            height: 7,
          ),
          Text(
            description,
            style: TextStyle(fontSize: 20, fontWeight: FontWeight.w400),
          ),
        ],
      ));
}