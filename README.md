# recycling--reuse
pollution
#include <stdio.h>

int main() {
    int choice, bottles, papers;
    int points;
    float trees_saved;

    printf("====================================\n");
    printf("  RECYCLING & REUSE TRACKER\n");
    printf("====================================\n");
    printf("1. Plastic Bottle Reuse\n");
    printf("2. Paper Recycling\n");
    printf("3. E-Waste Check\n");
    printf("4. Reuse Ideas\n");
    printf("Enter your choice (1-4): ");
    scanf("%d", &choice);

    if (choice == 1) {
        printf("\nWeek lo enni plastic bottles reuse chesav? ");
        scanf("%d", &bottles);
        points = bottles * 10;
        printf("\nSuper! Nuvvu %d Green Points sampadinchav!\n", points);
        printf("Tip: Bottle ni planter ga, pen stand ga vadukovachu.\n");
    }
    else if (choice == 2) {
        printf("\nEnni kg paper recycle chesav? ");
        scanf("%d", &papers);
        trees_saved = papers / 10.0;
        printf("\nWow! Nuvvu %.1f chetlanu kapadavu!\n", trees_saved);
        printf("1 kg paper recycle chesthe 2 kg CO2 thagguthundi.\n");
    }
    else if (choice == 3) {
        printf("\n--- E-WASTE CHECK ---\n");
        printf("Phone / Laptop padayithe dustbin lo veyyaku!\n");
        printf("Nearest E-waste collection center ki ivvu.\n");
        printf("Battery ni eppudu normal dustbin lo veyyaku.\n");
    }
    else if (choice == 4) {
        printf("\n--- REUSE IDEAS ---\n");
        printf("1. Old T-shirt -> Cleaning cloth\n");
        printf("2. Glass Jar -> Plant pot\n");
        printf("3. Newspaper -> Gift wrapping\n");
        printf("4. Cardboard Box -> Storage box\n");
        printf("5. Plastic Cover -> Dustbin cover\n");
    }
    else {
        printf("Wrong choice! 1-4 lopala ivvu.\n");
    }

    printf("\n--- REDUCE, REUSE, RECYCLE ---\n");
    printf("SAVE EARTH, SAVE FUTURE\n");
    return 0;
}