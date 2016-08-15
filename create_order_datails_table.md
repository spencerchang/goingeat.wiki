<?php

use Illuminate\Database\Schema\Blueprint;
use Illuminate\Database\Migrations\Migration;

class CreateOrderDetailsTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('order_details', function (Blueprint $table) {
            $table->increments('id');
            $table->bigInteger('order_id');
            $table->bigInteger('member_id');
            $table->bigInteger('bistro_id');
            $table->integer('pay_money',20)->unsigned();
            $table->integer('pay_money_fee',20)->unsigned();
            $table->integer('pay_money_ship',20)->unsigned();
            $table->integer('pay_money_total',20)->unsigned();
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::drop('order_details');
    }
}
