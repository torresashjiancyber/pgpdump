AC_INIT([pgpdump],[0.33])
AC_CONFIG_SRCDIR([pgpdump.c])

dnl Checks for programs.
dnl AC_PROG_INSTALL

dnl Checks for libraries with version constraints
dnl Require zlib >= 1.2.0 for security and compatibility
AC_CHECK_LIB(z, inflate, [], [
    AC_MSG_ERROR([zlib >= 1.2.0 is required])
])

dnl Require bzip2 >= 1.0.6 for security and compatibility
AC_CHECK_LIB(bz2, BZ2_bzBuffToBuffDecompress, [], [
    AC_MSG_ERROR([bzip2 >= 1.0.6 is required])
])

dnl Checks for header files.
AC_CONFIG_HEADERS([config.h])
AC_CHECK_INCLUDES_DEFAULT
AC_CHECK_HEADERS([unistd.h])
AC_CHECK_HEADERS([sys/time.h])
AC_CHECK_HEADERS([unixlib/local.h])

dnl Checks for typedefs, structures, and compiler characteristics.
AC_STRUCT_TIMEZONE

dnl Checks for library functions.

AC_SYS_LARGEFILE

AC_CONFIG_FILES([Makefile])
AC_OUTPUT
