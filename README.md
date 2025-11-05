Container(
  width: 390,
  height: 844,
  clipBehavior: Clip.antiAlias,
  decoration: BoxDecoration(
    gradient: LinearGradient(
      begin: Alignment(0.50, -0.00),
      end: Alignment(0.50, 1.00),
      colors: [const Color(0xFF006C8A), const Color(0xFF999999)],
    ),
  ),
  child: Stack(
    children: [
      Positioned(
        left: 16,
        top: 400,
        child: SizedBox(
          width: 369,
          height: 168,
          child: Text(
            ' EDUMAX',
            style: TextStyle(
              color: Colors.white,
              fontSize: 72,
              fontFamily: 'Mongolian Baiti',
              fontWeight: FontWeight.w400,
            ),
          ),
        ),
      ),
      Positioned(
        left: 64,
        top: 704,
        child: Container(
          width: 275,
          height: 69,
          decoration: ShapeDecoration(
            color: const Color(0xFFFFEF75),
            shape: RoundedRectangleBorder(
              borderRadius: BorderRadius.circular(60),
            ),
          ),
        ),
      ),
      Positioned(
        left: 98,
        top: 720,
        child: SizedBox(
          width: 222,
          height: 38,
          child: Text(
            '     Get started',
            style: TextStyle(
              color: Colors.black,
              fontSize: 32,
              fontFamily: 'Abhaya Libre',
              fontWeight: FontWeight.w400,
            ),
          ),
        ),
      ),
    ],
  ),
)
