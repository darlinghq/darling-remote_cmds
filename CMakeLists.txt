project(remote_cmds)

add_definitions(-w -nostdinc)

add_subdirectory(logger)
add_subdirectory(talk)
add_subdirectory(talkd)
add_subdirectory(telnet)
add_subdirectory(telnetd)
add_subdirectory(tftp)
add_subdirectory(tftpd)
add_subdirectory(wall)
