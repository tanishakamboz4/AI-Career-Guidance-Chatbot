print("================================")
print("   AI Career Guidance Chatbot")
print("================================")

name = input("Enter your name: ")

print("\nSelect your interest:")
print("1. Medical")
print("2. Computer Science")
print("3. Commerce")
print("4. Arts")

choice = input("\nEnter your choice (1-4): ")

print(f"\nHello {name}!\n")

if choice == "1":
    print("Recommended Careers:")
    print("- MBBS Doctor")
    print("- BAMS Doctor")
    print("- Physiotherapist")
    print("- Nurse")
    print("- Medical Researcher")

elif choice == "2":
    print("Recommended Careers:")
    print("- Software Engineer")
    print("- Data Scientist")
    print("- AI Engineer")
    print("- Web Developer")
    print("- Cyber Security Analyst")

elif choice == "3":
    print("Recommended Careers:")
    print("- Chartered Accountant")
    print("- Business Analyst")
    print("- Financial Advisor")
    print("- Investment Banker")

elif choice == "4":
    print("Recommended Careers:")
    print("- Journalist")
    print("- Teacher")
    print("- Graphic Designer")
    print("- Content Writer")

else:
    print("Invalid choice! Please run the program again.")

print("\nThank you for using AI Career Guidance Chatbot!")
