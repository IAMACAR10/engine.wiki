Using the engine is relatively simple. Inside your main function, you first want to call `init();`. This will initialize the basic libraries the project is using. Next, for graphics, you will need to create the renderer. Use the `initRender(char* windowname);` function for this. 
**EXAMPLE**

`int main(int argc, char ** argv){`

`    init();`

`    char name[] = "Example!";`

`    SDL_Renderer* rend = initRender(name);`

`    SDL_Quit();`

`    return 0;`

`}`

This will create a window with the name "Example!". From here, you can implement a game loop and add graphics & input. 