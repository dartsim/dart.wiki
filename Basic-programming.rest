.. _DART-Structure:

DART Structure
***************

So, how is DART organized?

Well, the big picture is:


Components
===========

Skeleton
---------

.. container:: enumeratevisibleitemswithsquare

   * *Skeleton* is the structure of highest level in DART ( we use it to represent Robots and Objects )
   * Composed primarily of BodyNodes.

BodyNode
----------

.. container:: enumeratevisibleitemswithsquare

   * *BodyNode* is more and less the equivalent of **LINK** in our old RST. 
   * A *BodyNode* connect to other *BodyNode* by using a *Joint*. Hence, it contains one *JointParent* and one or more *JointsChild*
   * Additionally, a *BodyNode* may contain a *Primitive* object, for rendering purposes

 
Joint
------

.. container:: enumeratevisibleitemswithsquare

   * A Joint connects two *BodyNodes*. This connection can  be fixed or not.
   * A Joint is composed mainly of Transforms. If the Joint is fixed, these Transforms are fixed too. This is useful to indicate constant geometric relations 
   * If the Joint is not fixed, then it has to have some *Degree of Freedom*. The joint is still formed by Transforms (variables)
   * So, summarizing, a joint can be formed by:

     #. Exclusively fixed transforms 
     #. Some fixed transforms and some variable transforms (at least 1 DOF)
     #. Exclusively variable transforms.


Transforms
------------

.. container:: enumeratevisibleitemswithsquare

   * Exactly the same as we all know. DART has various types, however, I will be using mainly:
  
     #. *TrfmTranslate* : Express a translation in three axis (x, y and z)
     #. *TrfmTranslateX* : Translation only in x
     #. *TrfmTranslateY* : Translation only in y
     #. *TrfmTranslateZ* : Translation only in z
     #. *TrfmRotateEulerX* : Rotation with respect to X axis
     #. *TrfmRotateEulerY* : Rotation with respect to Y axis
     #. *TrfmRotateEulerZ* : Rotation with respect to z axis

Dof
-----

.. container:: enumeratevisibleitemswithsquare

   * Degrees of Freedom. This are actually the old Joints in RST. You set a value and they change the configuration of your robot.


How to use it quick and dirty?
================================

#. Create a Skeleton object:

   .. code-block:: cpp

      kinematics::Skeleton robot;

#. Create a bunch of bodyNodes. For instance:

   .. code-block:: cpp

      kinematics::BodyNode *node0 = robot.createBodyNode( "Node0" ) ;
      kinematics::BodyNode *node1 = robot.createBodyNode( "Node1" ) ;


#. Create joints connecting two bodyNodes:

   .. code-block:: cpp

      kinematics::Joint* joint0 = new kinematics::Joint( node0, node1, "joint0" )

#. Add some transforms to the joints:

   a. If the transforms are fixed:

      .. code-block:: cpp

         kinematics::Transformation *trans = new kinematics::TrfmTranslateX( new kinematics::Dof(L0), "null" );   
         joint0->addTransform( trans, false );

   b. If the transform is variable (DOF):
   
      .. code-block:: cpp

         kinematics::Transformation *trans = new kinematics::TrfmRotateEulerX(new kinematics::Dof(0));   
         joints[0]->addTransform( trans, true );
         robot.addTransform( trans );

      Notice two important things:
    
      * When the transform is fixed we use **false** as second argument of *addTransform*
      * When the transform is not fixe we use **true** as second argument of *addTransform*. This automatically adds the DOF to the joint.
      * You have to manually ADD the Transform to the skeleton, at least as far as I know    

#. Now, you have created the BodyNodes. Now you have to really ADD them to the robot (your skeleton):

   .. code-block:: cpp

      robot.addNode( node0 );
      robot.addNode( node1 );

#. Finally, initialize your skeleton, so all the Transforms are updated, etc

   .. code-block:: cpp

      robot.initSkel();
   
#. There is still some more explanation needed but this is the broad idea.


Sample Code
============

You can grab it from `here <http://www.prism.gatech.edu/~ahuaman3/docs/GripDocs/Dart-Basics/code/Ex0.cpp>`_ or copy paste the snippet below. It works, I have tested it. It is sort of a copy of old LWA3

.. code-block:: cpp

   /**
    * @file Ex0.cpp
    * @brief Dart for Dummies Tutorial (Linux only)
    */

   #include "kinematics/Skeleton.h" 
   #include "kinematics/BodyNode.h"
   #include "kinematics/Joint.h"
   #include "kinematics/Dof.h"
   #include "kinematics/TrfmRotateEuler.h"
   #include "kinematics/TrfmTranslate.h"
   #include <iostream>
   #include <stdio.h>
   #include <string>

   using namespace std;
   using namespace Eigen;

   /**
    * @function main
    */
   int main( int argc, char* argv[] )
   {
      //-- Create a skeleton (mySkeleton)
      kinematics::Skeleton robot;

      int numNodes = 7;
      std::vector< kinematics::BodyNode* > nodes( numNodes );
      std::vector< kinematics::Joint* > joints( numNodes );


      //-- Create BodyNodes
      for( unsigned int i = 0; i < numNodes; i++ )
      { 
         char bname[5];
         sprintf( bname, "B%d", i );
         nodes[i] = robot.createBodyNode( bname ) ;
      }

      //-- Create joints
      for( unsigned int i = 0; i < numNodes; i++ )
      { 
         char jname[5];
         sprintf( jname, "J%d", i );
         if( i == 0 )
         { joints[i] = new kinematics::Joint( NULL, nodes[i], jname ); }
         else
         { joints[i] = new kinematics::Joint( nodes[i-1], nodes[i], jname ); }
      }


      kinematics::Transformation* trans;
      double L0 = 0.300;
      double L1 = 0.328;
      double L2 = 0.2765;
      double L3 = 0.1717 + 0.0283;

      /** Add Joint 0 DOF */

      kinematics::TrfmTranslateX* trans0;

      /** Joint 0 */
      trans = new kinematics::TrfmTranslateX( new kinematics::Dof(L0), "null" );   
      joints[0]->addTransform( trans, false );
  
      trans = new kinematics::TrfmRotateEulerX(new kinematics::Dof(0));   
      joints[0]->addTransform( trans, true );
      robot.addTransform( trans );

      /** Joint 1 */
      trans = new kinematics::TrfmRotateEulerY(new kinematics::Dof(0));   
      joints[1]->addTransform( trans, true );
      robot.addTransform( trans );

      /** Joint 2 */
      trans = new kinematics::TrfmTranslateX( new kinematics::Dof(L1), "null" );   
      joints[2]->addTransform( trans, false );

      trans = new kinematics::TrfmRotateEulerX(new kinematics::Dof(0));   
      joints[2]->addTransform( trans, true );
      robot.addTransform( trans );

      /** Joint 3 */
      trans = new kinematics::TrfmRotateEulerY(new kinematics::Dof(0));   
      joints[3]->addTransform( trans, true );
      robot.addTransform( trans );

      /** Joint 4 */
      trans = new kinematics::TrfmTranslateX( new kinematics::Dof(L2), "null" );   
      joints[4]->addTransform( trans, false );

      trans = new kinematics::TrfmRotateEulerX(new kinematics::Dof(0));   
      joints[4]->addTransform( trans, true );
      robot.addTransform( trans );

      /** Joint 5 */
      trans = new kinematics::TrfmRotateEulerY(new kinematics::Dof(0));   
      joints[5]->addTransform( trans, true );
      robot.addTransform( trans );

      /** Joint 6 */
      trans = new kinematics::TrfmTranslateX( new kinematics::Dof(L3), "null" );   
      joints[6]->addTransform( trans, false );

      trans = new kinematics::TrfmRotateEulerX(new kinematics::Dof(0));   
      joints[6]->addTransform( trans, true );
      robot.addTransform( trans );


      //-- Add them to the robot
      for( unsigned int i = 0; i < numNodes; i++ )
      {
         robot.addNode( nodes[i] );
      }
 
      //-- Initialize mySkeleton
      robot.initSkel();

      Eigen::VectorXd vals(7);
      vals << 0, -M_PI/2.0, -M_PI/4, -M_PI/4, 0, 0, 0;
      robot.setPose( vals , true, false);

      Eigen::VectorXd getPose(7);
      robot.getPose(getPose);
      std::cout << getPose << std::endl;

      for( unsigned int i = 0; i < numNodes; i++ )
      {
         Eigen::Matrix4d t = nodes[i]->getWorldTransform();
         std::cout<< "Loc ["<< i <<"] : "<<t(0,3) << " , "<< t(1,3)<< " , " << t(2,3) <<std::endl;
      }


      printf( "Our robot has %d nodes \n", robot.getNumNodes() );
      printf( "Our robot has %d joints \n", robot.getNumJoints() );
      printf( "Our robot has %d DOFs \n", robot.getNumDofs() );

      return 0;  

   } 


In case you want to see a CMake file for this, here is mine:

.. code-block:: cmake

   cmake_minimum_required( VERSION 2.8 )

   project( Ex0 )
   include_directories( . 
                     /home/ana/Software/dart/src
                     /home/ana/Software/dart/thirdparty/eigen-3.0.1 )

   set (CMAKE_CXX_FLAGS "-L /home/ana/Software/dart/lib" )

   set ( DART_LIBS collision
                   geometry
                   kinematics
	   	   utils )

   SET( SRC_FILES Ex0 )

   add_executable ( Ex0 ${SRC_FILES} ) 
   target_link_libraries( Ex0 ${DART_LIBS} )