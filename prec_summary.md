
***HYPRE***  (-pc_type hypre, -pc_hypre_type [http://dev.nti.tul.cz/trac/flow123d/attachment/wiki/prec_summary/hypre-2.8.0b_usr_manual.pdf]
    ** Approximate inverse - AI **
      * parasails (SPD + general) [http://dev.nti.tul.cz/trac/flow123d/attachment/wiki/prec_summary/parasails.pdf]
	  - FSAI algoritmus pro SPD -faktorizovana AI
	  - pro jine nez SPD bude chovani hodne podobne algoritmu SPAI
	  - velice efektivni paralelni
    ** Incomplete LU **
      * euclid (general)
	  - ILUT, ILU(k)
    ** Algebraic multigrid **
      * boomeramg (general)
	  
***SPAI*** (general)
    ** Approximate inverse - AI **
      * spai (general)
	  - velice efektivni paralelni
	  - domnivam se, ze neni zarucena SPD vlastnost predpodmineni

***PETSC***
    ** Incomplete Cholesky - ICC ** (-pc_type)
      * icc (SPD)
      * cholesky (SPD)
	- sekvencni,blokovy
	- rozdil mi zatim neni uplne jasny


----


***Domain decomposition***
    * **PCASM** ("asm")
           - overlaping schwartz, bez second level
    * **PCNN** ("nn")
           - balancing Neuman-Neuman
    * **PCEXOTIC** ( "exotic")
           - Two level Schwartz, (jak pouzivat ?)


***Algebraic multigrid***

   * **PCML** ("ml")
    - Trilinos
   * **PCPFMG** ("pfmg")
    - Hypre PFMG solver ??, for structured grids 
   * **PCSYSPFMG** ("syspfmg")
   * **PCASA** (asa)
    - "Adaptive Smoothed Aggregation (ASA)", M. Brezina, R. Falgout, S. Maclachlan  (Vypada to jako to o cem  mluvil Vanek na SNA 2011 a mohlo by to pro nas byt zajimave) 
					

***Ostatni pouzitelne parallelne***

   * **PCSHELL** ("shell") 
    - matrix free
   * **PCMG** ("mg") 
    - multigrid infrastructure
   * **PCKSP** ("ksp") 
    - vnitrni KSP jako predpodminovac	
   * ** PCCOMPOSITE** ("composite") 
    - aditivni a multiplikativni skladani PC
   * **PCFIELDSPLIT** ("fieldsplit")
    -  predpodmineni podmatic zvlast ruzne skladani, take implementace implicitniho Schur
   * **PCTFS** ("tfs")
    - paralel direct solver, for small problems (coarse)
   * **PCGALERKIN** ("galerkin")
    - Rt S R preconditioner, ? detaily
   * **PCLSC** ("lsc") 
    - Predpodmineni pro Schur complement (with SPLITFIELD)
   * **PCREDISTRIBUTE** ("redistribute")
    - Implementace load balancingu na matici pred resicem
   * **PCREDUNDANT** ("redundant") 
    - spusti nejaky PC na podmnozine procesu, snad pouzitelne
    - ? jak se skladaji dohromady ?
   * **PCPROMETHEUS** ("prometheus")
    - diagonal scaling by max. row value
   * **PCOPENMP** ("openmp") 
    - jako predpodminovac (vetsinou s -ksp_type preonly)
    - spusti solver na nekolika lokalnich vlaknech  (see documentation for PetscOpenMPMerge)



*** CUDA ***

   * **PCAINVCUSP** ("ainvcusp")

   * **PCSACUSPPOLY** ("sacusppoly")

   * **PCBICGSTABCUSP** ("bicgstabcusp")

   * **PCSACUSP** ("sacusp")


*** Nezarazene ***

   * **PCEISENSTAT** ("eisenstat")
     - sekvencni,blokovy
     - verze SSOR nebo SGS uzivajici "Eisenstat's trick" pro redukci poctu flop
   * **PCGASM** ("gasm")
     - paralelni
     - omezena ASM
     - kazdy blok vnitrne resen vlastnim KSP
   * **PCPBJACOBI** ("pbjacobi")
     - paralelni
     - blokovy jacobi na kazdem bloku, ktery se dale resi vlastnim KSP
   * **PCMAT** ("mat")
     - explicitni typ predpodmineni pro KSP
     - aproximace inverze se definuje pomoci: PCSetOperators() or KSPSetOperators()
   * **PCPARMS** ("parms")
     - paralelni
     - algebraicky rekurzivni multiurovnovy resic
     - pARMS balik
   * **PCHMPI** ("hmpi")
     - predpodmineni napric nekolika MPI procesy
   * **PCSUPPORTGRAPH** ("supportgraph") [[http://dev.nti.tul.cz/trac/flow123d/attachment/wiki/prec_summary/hypre-2.8.0b_usr_manual.pdf]]
     - diagonalni typ kombinatorickeho predpodmineni 
   * **PCCP** ("cp")
     - z manualu: "This is a terrible preconditioner and is not recommended, ever!"
   * **PCSVD** ("svd")
     - predpodmineni definovane pomoci pseudoinverze zalozene na  SVD 



*** Standardni typy predpodmineni ***

   * **PCJACOBI** ("jacobi")

   * **PCSOR** ("sor")

   * **PCLU** ("lu")

   * **PCBJACOBI** ("bjacobi")

   * **PCILU** ("ilu")


*** Nezname typy predpodmineni ***

   * **PCGAMG ("gamg")

   * **PCBFBT ("bfbt")

   * **PCPYTHON ("python")