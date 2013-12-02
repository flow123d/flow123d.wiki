Doxygen is a tool for generating program documentation from the program sources and specially formated comments. It's very useful and can produce 
nice documentation, but it is quite sensitive on the place where you put your additional comments. This text provides just few typical use cases.

# Build source documentation

From a root directory of a particular Flow123 branch, invoke:
	
	make online-doc 
	
and open `doc/source_documentation.html` in your favorite web browser.


# Example of class documentation
	
	/**
	 * @brief Class for demonstration of Doxygen
	 *
	 * This block should contain purpose of the class, how to apply this class, and main class mechanisms.
	 * You can use variable and function names in your documentation which should be automatically recognized by doxygen 
	 * and linked to their documentation. But occasionally you will have to use explicit doxygen keyword (e.g. @fn some_function). 
	 * You have to use @def SOME_MACRO to produce reference to macro definition.
	 */
	
	 class X {
	    /// Usual default constructor
	    X::X {};
	    /**
	     * @brief Deep copy constructor.
	     *
	     * For more complicated methods you can spare couple of lines to describe their purpose, parameters
	     * ( like @param[in] x is incoming object to be copied ), pre-conditions i.e. what you assume, result of the function 
	     * and possible side effects
	     */ 
	    X::X(const X x) { ... }
	  private:
	    int size;     ///< Simple member comment after its declaration.
	    /// Simple member comment before its declaration (default) and recommended
	    int * array;  
	 }
	


# Flow123d documentation rules

* Put class and function documentation in the header files.
* Write documentation for all new class members and methods.
* Check your documentation produced by doxygen.
* Examples of well enough documented classes: `VectorId`, `SparseGraph`, `Distribution`
