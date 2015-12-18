#Creating a Simple Platformer with NmEngine
####Index
1. Prologue
2. Setting up NmEngine
3. Creating the game window
4. Setting up a menu screen
5. Creating a player
6. Moving your player
7. Designing levels
8. Moving between levels
9. End Screen

---
#### 1. Prologue
This tutorial assumes you know how to use your IDE of choice and that you have basic knowledge of java syntax and object oriented programming, if not, some good resources to start with are [thenewboston's] (https://www.youtube.com/channel/UCJbPGzawDH1njbqV-D5HqKw) java tutorial series', along with the java documentation on the oracle website. Good luck!

#### 2. Setting Up Nmengine
Setting up NmEngine is simple, all you have to do is add the jar to your project's build path. After you've added the jar, you can reference and import NmEngine class' like any other library

#### 3. Creating the Game Window
To create a basic game window in Engine, you simply create an instance of me.nimnon.nmengine.Game


	import java.awt.Color;

	import me.nimnon.nmengine.Game;
	import me.nimnon.nmengine.state.State;
	public class Main {
		private static int width = 400;
		private static int height = 400;
		private static String title = "NmEngine Demos";
		private static State state = new MenuState();
		private static int tps = 60;
		private static int zoom = 1;
		private static Color backgroundColor = new Color(255-30, 255-30, 255);
		
		public static void main(String[] args) {
			new Game(width, height, title, state, tps, zoom, backgroundColor);
		}
	}

After the Game class is instanced, it automatically creates a window of specified size and loads the state provided