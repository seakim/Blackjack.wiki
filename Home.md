var inquirer = require("inquirer");

/**
 * USER ACTIONS: cutCard, bet, deal hit, stand, doubleDown, insurance, surrender
 * GAME ACTIONS: burnCard, blackjack, bust, push, pair, upcard
 * OTHER PROPERTIES: bettingLimit
 */

// bug: calculateValue() - for Ace
 
 
var playerSetup = require('./player.js');
var cardSetup = require('./card.js');

var GamePlay = (function () {

    /** SETUP SHOE OF DECKS */
    var shoe = cardSetup.shoe;
    cardSetup.shuffleDecks();

    /** SETUP DEALER AND PLAYERS */
    var dealer = playerSetup.dealer,
        players = playerSetup.players;
    playerSetup.addPlayer("Sean",1000);
    playerSetup.addPlayer("James",1000);

    /** SETUP CURRENT PLAYER */
    var current = 0;
    var currentPlayer = players[current];

     /**  */
 
    /** CALCULATE HANDS VALUE */
    var calculateCardValue = function (card) {
        var cardValue = 0;
        if (card[1] === 0) {
            if (cardValue > 10) {
                console.log("22?")
                cardValue += 1;
            } else {
                cardValue += 11;
            }
        } else if (card[1] >= 9 && card[1] <= 12) {
            cardValue += 10;
        } else {
            cardValue += card[1] + 1;
        }
        return cardValue;
    };
 
    /** DEAL 2 CARDS TO THE PLAYERS AND THE DEALER */
    var deal = function () {
        for (var i = 0; i < 2; i++) {
            for (var j = 0; j < playerSetup.players.length; j++) {
                var dealtCardtoPlayers = cardSetup.shoe.shift();
                playerSetup.players[j].handArea.push(dealtCardtoPlayers);
                playerSetup.players[j].handValue += calculateCardValue(dealtCardtoPlayers);
                // playerSetup.players[j].handValue = 21; // for testing 
            }
            var dealtCardtoDealer = cardSetup.shoe.shift();
            
        //  comment the below and test
            playerSetup.dealer.handArea.push(dealtCardtoDealer);
            playerSetup.dealer.handValue += calculateCardValue(dealtCardtoDealer);
            // playerSetup.dealer.handValue = 21; // for testing 

        //  calculateCardValue does not work (asyncronous)
        //  uncomment the below and test
            // playerSetup.dealer.handArea.push([0,0]);
            // playerSetup.dealer.handValue += calculateCardValue([0,0]);
            // console.log(playerSetup.dealer.handValue);
        }
    }
     
    var resetPlayerStatus = function () {
        if (currentPlayer !== dealer) {
            currentPlayer.betAmount = 0;
            currentPlayer.handArea = [];
            currentPlayer.handValue = 0;
        }
    }
 
    /** USER ACTIONS */
    /** BEFORE DEAL ACTIONS: cutCard, bet */
    var cutCard = function (num) {
        cardSetup.shoe = cardSetup.shoe.concat(cardSetup.shoe.splice(0, num));
    }
    var bet = function (amt) {
        currentPlayer.budget -= amt;
        currentPlayer.betAmount = amt;
        if (current < players.length - 1) {
            current += 1;
            currentPlayer = players[current];
        } else {
            current = 0;
            currentPlayer = players[current];
        }
    }

    /** AFTER DEAL ACTIONS: hit, doubleDown, stand, insurance, surrender */
    var hit = function () {
        var dealtCardtoPlayers = cardSetup.shoe.shift();
        currentPlayer.handArea.push(dealtCardtoPlayers);
        currentPlayer.handValue += calculateCardValue(dealtCardtoPlayers);
        if (currentPlayer.handValue > 21) {
            currentPlayer.resetPlayerStatus();
        }
        play();
    }
    var doubleDown = function () {
        hit();
        currentPlayer.budget -= currentPlayer.betAmount;
        currentPlayer.betAmount += currentPlayer.betAmount;
        if (currentPlayer.handValue > 21) {
            currentPlayer.resetPlayerStatus();
        }
        toNextPlayerIncludeDealer();
        play();
    }
    var stand = function () {
        toNextPlayerIncludeDealer();
        play();
    }
    var surrender = function () {
        resetPlayerStatus();
        toNextPlayerIncludeDealer();
        play();
    }

    var toNextPlayer = function () {
        if (current < players.length - 1) {
            current += 1;
            currentPlayer = players[current];
        } 
        else {
            current = 0;
            currentPlayer = players[current];
        }
    }
    var toNextPlayerIncludeDealer = function () {
        if (current < players.length - 1) {
            current += 1;
            currentPlayer = players[current];
        } 
        else {
            current = 0;
            currentPlayer = dealer;
        }
    }

    var optionWithDoubleDown = {
        name: "select", type: "list", message: "OPTIONS:",
        choices: [ "HIT", "DOUBLEDOWN", "STAND", "SURRENDER" ]
    }
    var optionRegular = {
        name: "select", type: "list", message: "OPTIONS:",
        choices: [ "HIT", "STAND", "SURRENDER" ]
    }

    var checkForInsurance = function () {
        inquirer.prompt({
            name: "insurance", type: "confirm", message: "INSURANCE? :"
        }).then(function(res) {
            if (res.insurance) {
                currentPlayer.insuranceAmount = currentPlayer.betAmount / 2;
                currentPlayer.budget -= insuranceAmount;
            }
            toNextPlayer();
        });
    }
    var payOutForInsurance = function () {
        if (currentPlayer.insuranceAmount !== 0) {
            currentPlayer.budget += currentPlayer.insuranceAmount * 2;
        }
        toNextPlayer();
    }

    var play = function () {
        /** CASE DEALER FACECARD === ACE: */
        if (dealer.handArea.length === 2 && dealer.handArea[0][1] === 0) {
            for (var i = 0; i < players.length; i++) {
                checkForInsurance();
            }
            /** CASE DEALER HANDVALUE === 21: */
            if (dealer.handValue === 21) {
                console.log("Dealer has BLACKJACK.")
                for (var i = 0; i < players.length; i++) {
                    payOutForInsurance();
                }
            }
        /** CASE USER HAS 2 CARDS ON HAND: */
        } else if (currentPlayer.handArea.length === 2) {
            if (currentPlayer.handValue === 21 && dealer.handValue !== 21) {
                /** BLACKJACK */
                currentPlayer.budget += currentPlayer.betAmount * 2.5;
                resetPlayerStatus();
                toNextPlayer();
            } else {
                /** OPTION INCLUDES DOUBLEDOWN */
                inquirer.prompt(
                    optionWithDoubleDown
                ).then( function(response) {
                    action(response.select);
                });
            }
        /** CASE USER HAS MORE THAN 2 CARDS ON HAND: */
        } else {
            inquirer.prompt(
                optionRegular
            ).then( function(response) {
                action(response.select);
            });
        }
    }

    var action = function (res) {
        switch (res) {
            case "HIT":
                hit();
                break;
            case "STAND":
                stand();
                break;
            case "DOUBLEDOWN":
                doubleDown();
                break;
            case "SURRENDER":
                surrender();
                break;
        }
    }
    
    var payOut = function () {
        current = 0;
        for (var i = 0; i < players.length; i++) {
            if (currentPlayer.handValue > dealer.handValue) {
                currentPlayer.budget += currentPlayer.betAmount * 2;
            }
            resetPlayerStatus();

        }
        currentPlayer = currentPlayer[current];
    }
    return {
        init: function () {
            /** FIRST USER GET TO CUT CARDS */
            cutCard(30);

            /** PLAYERS BET BEFORE DEAL */
            // temporarily using for loop to automate the bet
            for (var i = 0; i < players.length; i++) {
                bet(50);
            }

            /** DEAL 2 CARDS TO THE EACH PLAYERS & THE DEALER */
            deal();

            // console.log(players);
            // console.log(dealer);
            // console.log("\n");

            // play();


            /** TESTING FOR PLAYER ACTIONS */
            // console.log(currentPlayer);
            // hit(); // adds a new hard and value to currentPlayer;
            // doubleDown(); // double the bet amount, hit once, and move to the next player;
            // stand(); // move to the next player;
            // surrender(); // reset currentPlayer's status and move to the next player;
            // console.log(players[0]);
            // console.log(currentPlayer);


            /** TESTING FOR CURRENT PLAYER */
            // console.log(currentPlayer);
            // toNextPlayer();
            // console.log(currentPlayer);
            // toNextPlayer();
            // console.log(currentPlayer);
            /** */
        }
    }
 })();
 

GamePlay.init();




//  /** SIMULATION TEST */
//  // gamePlay.cutCard(10);
//  gamePlay.deal();
 
//      // does not update currentPlayer
//  // console.log(gamePlay.toNextPlayer());
 
//  console.log(gamePlay.dealer);
// //  console.log(gamePlay.currentPlayer);
 
//  gamePlay.bet(25);
 
//  // gamePlay.insurance();
//  // gamePlay.hit();
//  // gamePlay.doubleDown();
//  // gamePlay.stand();
//  // gamePlay.surrender();
 
//  gamePlay.toNextPlayer();
// //  console.log(gamePlay.toNextPlayer());
//  console.log(gamePlay.currentPlayer);