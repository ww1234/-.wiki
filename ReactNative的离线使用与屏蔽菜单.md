# ReactNative的离线使用
  1. 使用 `curl http://localhost:8081/index.ios.bundle?platform=ios -o main.jsbundle `生成一个jsbundle
  2. 将生成的jsbundle拖入项目的根目录下
  3. 使用 `NSURL *jsCodeLocation = [[NSBundle mainBundle] URLForResource:@"main" withExtension:@"jsbundle"];`
 
# 菜单屏蔽
   Product → Scheme → Edit Scheme... (or press ⌘ + <). 然后将debug改成release就可屏蔽调试菜单