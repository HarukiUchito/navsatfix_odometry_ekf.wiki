<launch>

    <arg name="exp_location" default="ex_09_25_02"/>

    <arg name="scan_topic" default="/scan"/>
    <arg name="odom_frame" default="/odom_with_imu"/>

    <node name="republish_webcam" type="republish" pkg="image_transport" output="log" args="compressed in:=/webcam/image_raw raw out:=/webcam/image_raw" />
<!--
    <node name="republish_sats" type="republish" pkg="image_transport" output="log" args="compressed in:=/camera/image_raw raw out:=/camera/image_raw" />

    <node pkg="navsatfix_trajectory_manager" name="navsatfix_trajectory_rtklib" type="navsatfix_trajectory_manager_node" output="log">
        <param name="navsatfix_to_be_visualized" type="string" value="navsatfix_rtklib"/>
    </node>

    <node pkg="navsatfix_trajectory_manager" name="navsatfix_trajectory_flexpak6" type="navsatfix_trajectory_manager_node" output="log">
        <param name="navsatfix_to_be_visualized" type="string" value="flexpak6_handler/nmea_msg"/>
    </node>

    <node pkg="amcl" type="amcl" name="amcl" output="log" args="scan:=$(arg scan_topic) amcl_pose:=org_amcl_pose particlecloud:=org_particlecloud">
        <param name="~odom_frame_id" value="$(arg odom_frame)"/>
    </node>
-->

    <node name="rtklibros" pkg="rtklibros" type="rtklibros_node" output="screen" args="-t 5 -l" launch-prefix="xterm -e"/>
    <!-- Common params for rtklibros-->
    <rosparam command="load" ns="rtklibros" file="$(find gnss_amcl)/params/rtklib_exp.yaml"/>
    <include file="$(find gnss_amcl)/launch/sub/rtklib_pos_specific/$(arg exp_location).launch"/>

    <arg name="odom_topic" default="odom_with_covariance"/>
    <arg name="imu_topic" default="imu_with_covariance"/>

    <rosparam command="load" file="$(find gnss_amcl)/params/rl_ekf_covariance.yaml"/>
    <node pkg="odom_add_covariance" name="odom_add_covariance" type="odom_add_covariance_node" output="log"/>
    <node pkg="imu_add_covariance" name="imu_add_covariance" type="imu_add_covariance_node" output="log"/>


    <node pkg="robot_localization" type="ekf_localization_node" name="ekf_odom_imu" clear_params="true" output="screen">
        <rosparam command="load" file="$(find entry_point)/param/robot_localization/odom_imu.yaml" />
        <param name="imu0" value="$(arg imu_topic)"/>
        <param name="odom0" value="$(arg odom_topic)"/>
        <remap from="odometry/filtered" to="/odometry/filtered_with_imu"/>
    </node>

    <node pkg="navsatfix_odometry_ekf" name="navsatfix_odometry_ekf" type="navsatfix_odometry_ekf_node" output="screen">
        <rosparam command="load" file="$(find navsatfix_odometry_ekf)/param/config.yaml"/>
    </node>
    
    <!-- RobotModel -->
    <include file="$(find entry_point)/launch/sub/rvizmodel.launch"/>

<!--
    <arg name="rvizconfig" default="$(find gnss_amcl)/config/rl_test_exp.rviz" />
    <node pkg="rviz" type="rviz" name="rviz" output="log" args="-d $(arg rvizconfig)"/>
-->
</launch>
