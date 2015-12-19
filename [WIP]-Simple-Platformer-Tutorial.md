#Creating a Simple Platformer with NmEngine
####Index
1. [Prologue](#1-prologue)
2. [Setting up NmEngine](#2-setting-up-nmengine)
3. [Creating the game window](#3-creating-the-game-window)
4. [Setting up a menu screen](#4-setting-up-a-menu-screen)
5. [Creating a player and playstate](#5-creating-a-player-and-playstate)
6. [Moving your player](#8-moving-your-player)
7. [Designing levels](#7-designing-levels)
8. [Moving between levels](#8-moving-between-levels)
9. [End Screen](#9-end-screen)

---
#### 1. Prologue
This tutorial assumes you know how to use your IDE of choice and that you have basic knowledge of java syntax and object oriented programming, if not, some good resources to start with are [thenewboston's] (https://www.youtube.com/channel/UCJbPGzawDH1njbqV-D5HqKw) java tutorial series', along with the java documentation on the oracle website. Good luck!

#### 2. Setting Up NmEngine
Setting up NmEngine is simple, all you have to do is add the jar to your project's build path. After you've added the jar, you can reference and import NmEngine class' like any other library

#### 3. Creating the Game Window
To create a basic game window in Engine, you simply create an instance of me.nimnon.nmengine.Game

	import java.awt.Color;

	import me.nimnon.nmengine.Game;
	import me.nimnon.nmengine.state.State;
	public class Main {
		private static int width = 400;
		private static int height = 400;
		private static String title = "NmEngine Platformer";
		private static MenuState state = new MenuState();
		private static int tps = 60;
		private static int zoom = 1;
		private static Color backgroundColor = new Color(255-30, 255-30, 255);
		
		public static void main(String[] args) {
			new Game(width, height, title, state, tps, zoom, backgroundColor);
		}
	}

After the Game class is instanced, it automatically creates a window of specified size and loads the state provided

#### 3. Setting Up a Menu Screen
You'll notice that we instance a MenuState that doesn't exist in the last step, we'll create that now, the state class is a simple extension of the group class, a state has a collection of children that it updates and draws, the basic format of the state class is

	import me.nimnon.nmengine.Game;
	import me.nimnon.nmengine.entity.Sprite;
	import me.nimnon.nmengine.state.State;
	
	public class MenuState extends State {
	
		public void create() {
			super.create();
		}
	
		public void update() {
			super.update();
		}
	}

When a state is instanced and switched to, the create event is fired, you can use this to add objects to the state, for our menu state We're going to add some title text, and a start button!

We start by instancing the title text and button

	Text title;
	Button startButton;
	
	public void create() {
		super.create();
		
		title = new Text(32, 32, "NmEngine Platformer!", 24);
		title.color = Color.black;
		add(title);
		
		startButton = new Button("Start!",32, 76,128,32) {
			
			@Override
			public void onPress() {
				
			}
		};
		startButton.color = Color.black;
		add(startButton);
		
	}

Notice the start button code, since java cannot pass methods through parameters as callbacks, you must define what the button does when you instance it, in this case, we switch the state to the playstate, which we are about to make

#### 4. Creating a Player and PlayState
Setting up the PlayState is easy, we just instance two classes, one is the player (We havent created him quite yet) the other is a temporary floor sprite.

	import me.nimnon.nmengine.entity.Sprite;
	import me.nimnon.nmengine.state.State;
	import me.nimnon.nmengine.util.Physics;
	
	public class PlayState extends State {
	
		public Player player;
		public Sprite sprite;
	
		public void create() {
			super.create();
	
			player = new Player(200 - 12, -32);
			add(player);
	
			sprite = new Sprite(0, 400 - 16, 400, 32);
			sprite.makeGraphic();
			add(sprite);
		}
	
		public void update() {
			super.update();
			
			Physics.collide(player, sprite);
			
		}
	}
