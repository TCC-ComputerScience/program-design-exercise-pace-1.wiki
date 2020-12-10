#include <iostream>
#include <iomanip>

using namespace std;

const int gridSize = 10;

//create board                               //Currently when compiled and ran only a 10x10 board of "waves" is outputted
void GameBoard(int[][gridSize]);

//Allows the user to place their ships
void PlaceShips (int board[][gridSize]);

//output board to screen
void PrintBoard(int[][gridSize]);

//Find letter and number combo, such as B4
bool FindLocation(int[][gridSize], int guess, int &xPos, int &yPos);

//Check the guessed location
bool CheckLocation(int[][gridSize], int, int, int, int);

int main(){

    int board[gridSize][gridSize];
    int guessNum, xPos, yPos;        //initializing variables within main
    int xGuess, yGuess;
    int guessCount = 0;

//Create board
    GameBoard(board);


// Print board
    PrintBoard(board);

    return 0;
}

//create board
//Pre:An established grid size used within an array
//Post:Creates a 10x10 gameboard
void GameBoard(int board[][gridSize]){

    for (int i = 0; i < gridSize; i++){
        for (int j = 0; j < gridSize; j++)  //creates board from array
            board[i][j] = 1;
    }

}

//Allows the user to place their ships
//Pre:A 10x10 gameboard
//Post:Placed "#"'s in the desired places where user placed ships should be
void PlaceShips (int board[][gridSize]){
//done using for statements, such as for i = 3 and j = 5, cout # instead of ~
//use pointer to find the specific spot in the array and change the value in the node
}

//output board to screen
//Pre:A created game board with the locations of all the ships
//Post:A screen outputted with "#" for the location of the ships and the rest of the spaces filled in with "~"
void PrintBoard(int board[][gridSize]){
    for (int i = 0; i < gridSize; i++){   //outputs board, aka waves
        for (int j = 0; j < gridSize; j++)
            cout << "~" << "  ";

        cout << endl;
    }
}

//Find letter and number combo, such as B4
//Pre:A completely finished and outputted game board composed of "~" and "#"
//Post:Taking user input and finding the corresponding region of the board
bool FindLocation(int board[][gridSize], int num, int &xPos, int &yPos) {


}

//Check the guessed location
//Pre:Reading the area guessed in the game board and checking the value of it
//Post:If the user guessed the location of a ship correctly, a "H" is swapped with the "#"
//if the user did not guess correctly, a "." is swapped with the "#"
bool CheckLocation(int board[][gridSize], int xGuess, int yGuess, int xPos, int yPos){


}
