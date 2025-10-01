add_subdirectory(chessboard)

add_executable(chess main.cpp)

target_link_libraries(chess PRIVATE chessboard)