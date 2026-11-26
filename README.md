fun main() {
    println("----- KOTLIN NULL SAFETY (EXP 28) -----")

    // 1. Nullable and Non-nullable variables
    println("\n1. Nullable and Non-nullable Variables")

    var nonNullable: String = "Kotlin"
    var nullable: String? = "Hello"

    println("Non-nullable String: $nonNullable")
    println("Nullable String: $nullable")

    // Uncommenting the following line causes a compile-time error:
    // nonNullable = null

    nullable = null
    println("Nullable after assigning null: $nullable")

    // 2. Safe Call Operator (?.)
    println("\n2. Safe Call Operator")

    val name: String? = "Harshit"
    println("Name length: ${name?.length}")

    val nullName: String? = null
    println("Null name length: ${nullName?.length}")

    // 3. Elvis Operator (?:)
    println("\n3. Elvis Operator")

    val userName: String? = null
    val resultName = userName ?: "Guest"
    println("Name with default value: $resultName")

    // 4. Not-null Assertion (!!) with try-catch
    println("\n4. Not-null Assertion with try-catch")

    val text: String? = null

    try {
        println("Text length: ${text!!.length}")
    } catch (e: NullPointerException) {
        println("NullPointerException caught: ${e.message}")
    }

    println("\nProgram completed safely.")
}
# lab14question2
